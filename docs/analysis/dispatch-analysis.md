# AutoWonder dispatch 调度逻辑分析

核心代码：`src/main/java/com/aliyun/autowonder/dispatch/`（约 1.3 万行），主类 `DispatchService.java`（2459 行）。状态机与时序图见 [dispatch-diagrams.md](dispatch-diagrams.md)。

## 1. 核心模型

`dispatch` 表的一行表示一次执行：某个对象（工单或定时任务 Run）的某个 SDLC 步骤、第几次尝试，交给某个数字员工的某个执行器。

- **幂等键**：普通派发为 `工单ID:步骤ID:attempt`，定时任务前缀 `SCHEDULED_TASK_RUN:`，交接派发为 `handoff:来源派发ID`。数据库唯一索引兜底，并发插入时捕获 `DuplicateKeyException` 并返回已写入的行。
- **状态机**（`DispatchStatus.java`）：`PENDING → PACKAGING → DISPATCHED → ACKED → RUNNING → SUCCEEDED / FAILED / TIMEOUT / CANCELED`，另有暂停分支 `PAUSING / PAUSED / PAUSE_FAILED / WAITING_FOR_PAUSE`。
- **所有状态变更都用 `version` 乐观锁（CAS）**：更新失败说明其他线程或节点已先修改，当前流程直接放弃。

## 2. 入队

- **人工指派**：工单指派给数字员工时发布 `WorkitemAssignedEvent`，`DispatchAssignmentListener` 在事务提交后（`AFTER_COMMIT`）异步处理，指派回滚时不会下发。
- **其他入口**：交接（`enqueueHandoff`）、评论交互或返工、继续/恢复（`continueDispatch`）、定时任务 Run，均通过 `enqueue*` 插入 `PENDING` 行。
- **触发执行**：通常用 `runPendingAfterCommit`，在业务事务提交后于线程池中调用 `runPending`，调用方不被打包或网络发送阻塞。

## 3. `runPending` 主流程

1. 获取单条派发 Redis 锁 `dispatch:lock:{id}`（30 秒），重新读库并确认状态为 `PENDING`。
2. 检查屏障与退避：工作流快照或恢复流程是否已隔离该行，`dispatch_recovery.next_retry_at` 是否已到。
3. 确定数字员工版本；定时任务必须使用快照冻结的版本，不回落到当前在线版本。
4. 预检管理状态：员工下线、SDLC 停用、工作空间删除。
5. 获取按员工的容量锁 `dispatch:agent-capacity:{agentId}`（10 秒），选择执行器，CAS 到 `PACKAGING`，随即释放容量锁。
6. 冻结 debug 开关与模型选择，组装上下文，打 zip 包上传 OSS 并签名。
7. **准入事务**（`DispatchAdmissionService`）：独立事务（`REQUIRES_NEW`），按「工单 → 员工 → SDLC」顺序加行锁，复查管理状态后 CAS `PACKAGING → DISPATCHED`。事务提交即获得发送授权；CAS 失败方绝不发送。
8. 工单状态从「初始」自动推进到「进行中」，再经 `WsDispatchTransport` 发送：执行器连在本节点则直发 WebSocket，否则发布到 Redis 频道 `node:dispatch:broadcast` 由持有连接的节点转发。

**失败处理**

- 配置类永久错误（OSS 配置、打包输入）：直接 `FAILED`。
- 临时错误：`retryPackaging` 退回 `PENDING`，指数退避（基础延迟 × 2ⁿ，n 最大 8），有次数上限。
- 发送失败不回退状态：任务可能已送达，保持 `DISPATCHED` 等待 ACK 或超时对账，宁可不重发也不重复执行。

## 4. 选执行器：`ExecutorSelector`

- **候选**：Redis 集合 `agent:execs:{agentId}` 中的在线执行器。恢复类任务优先原执行器；`CONTINUOUS` 模式必须用原执行器（`selectStrict`），本地 CLI 会话不能迁移。
- **已用容量**：数据库中占用该执行器的派发与执行器上报的运行中任务取并集，再加占用容量的对话轮次。
- **预留槽位**：正式任务最多使用「容量 − 1」，留一个给评论交互。
- **协议能力协商**：任务用到环境变量、真人请求或轻量 checkpoint 时，只选声明支持对应特性的执行器。
- **轮询**：符合条件的执行器之间用 Redis `INCR` 游标轮询（TTL 7 天）。
- **选不到时**（`DispatchWaitingReason`）：无容量、离线、恢复中等可重试原因留在 `PENDING`；员工未发布、版本不兼容等永久原因直接 `FAILED`。

## 5. 回传处理

- `TASK_ACK`：`DISPATCHED → ACKED`。
- `TASK_PROGRESS`：转为 `RUNNING`，持久化运行事件。
- `TASK_BUSY`：退回 `PENDING`，2 秒后重试。
- `TASK_RESULT` 统一由 `DispatchResultCoordinator` 处理：
  - 以 `resultId` + 内容哈希记录决议，重发时返回首次结论；
  - 拒绝：非当前执行器、已取消、已终态、已暂停、已被恢复流程隔离；
  - 成功结果须带与平台记录一致的完成 checkpoint 回执（V2 协议）；
  - 执行器自身故障退回 `PENDING` 改派，会话恢复类故障最多改派 1 次；
  - 其余进入 `onResult`：写终态、审计、进化遥测、发布 `DispatchSucceededEvent`、应用 `workflowPlan`、处理交接，最后 `drainPending` 继续派发该员工的排队任务。

## 6. SDLC 推进与交接

`SdlcDriver.onSuccess/onFail` 固定返回 `STOP`，不再负责路由。下一步交给谁由执行中的数字员工按 SDLC 说明发出 `TASK_HANDOFF` 决定。`docs/scheduler-executor-protocol.md` 中「调度器按 SDLC 排下一棒」的描述与当前代码不一致。

`HandoffService`：

1. 锁工单行防止与评论返工并发；来源派发已取消或被返工替代则拒绝。
2. 同一来源派发已创建下游派发时直接复用，仍为 `PENDING` 则再触发派发。
3. 交给真人：依次尝试指定的人、指派操作人、工作空间所有者。
4. 交给数字员工：角色解析为在线员工；同一来源对同一目标自动交接满 5 次则转真人。否则切到目标员工 SDLC 第一步并入队交接派发；目标员工处理过该工单时标记 `RETURNING_WORKER` 从上次进度恢复。
5. 目标角色无在线员工时回退给真人。

## 7. 自愈机制

`DispatchCompensationTask` 每 30 秒运行，Redis 全局锁保证集群单节点执行。

| 卡住的状态 | 判定时间 | 处理 |
| --- | --- | --- |
| `PENDING` | 超过 1 分钟 | 重新调用 `runPending` |
| `PACKAGING` | 超过 5 分钟 | 退回重试，次数用完则 `FAILED` |
| `DISPATCHED`（未 ACK） | 超过 2 分钟 | 置为 `TIMEOUT`，需人工确认后重试 |
| `PAUSING` / `PAUSE_FAILED` | 超过 2 分钟 | 暂停超时后释放 |
| `ACKED` / `RUNNING` | 超过 60 分钟 | 工单任务仅在执行器清单可信时对账；定时任务直接超时 |

`DispatchDrainScheduler` 按员工定期清理排队任务；执行器心跳会提前唤醒因满载退避的任务。

## 8. 并发与一致性设计

- Redis 锁减少重复劳动（过期不影响正确性），数据库 CAS 保证正确性，准入事务是管理操作与发送之间的唯一裁决点。
- 打包、上传、网络发送都在事务之外，不在持有数据库锁时做慢操作。
- 入队、回传、交接均可重放去重。
- 发送结果不确定时不自动重发。

## 9. 问题与风险

- **复杂度高**：`DispatchService` 2459 行，大量 setter 可选注入与 `recoveryService == null ? A : B` 分支，新旧逻辑并存。
- **死代码**：`DriveResult.ENQUEUE/RETRY`、`act()` 的 ENQUEUE 分支、`retry()`、`SdlcDriver` 构造函数未使用参数。
- **跨节点广播不可靠**：Redis pub/sub 不保证送达，丢失后需等 2 分钟补偿置为 `TIMEOUT` 再人工重试。
- **改派会重新执行**：已产生的外部副作用依赖 checkpoint 与交付来源继承兜底。
- **文档与代码不一致**：见第 6 节。
