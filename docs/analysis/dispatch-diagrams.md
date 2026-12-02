# AutoWonder dispatch 状态机与时序图

## 1. 派发状态机
```mermaid
stateDiagram-v2
    direction TB
    [*] --> PENDING: enqueue* 入队(幂等键)
    [*] --> WAITING_FOR_PAUSE: 评论返工(等前序暂停)
    WAITING_FOR_PAUSE --> PENDING: 前序已暂停/终态 releaseInteractionRework
    WAITING_FOR_PAUSE --> CANCELED: 取消返工

    PENDING --> PENDING: 无容量/离线/退避 (waiting, 可重试)
    PENDING --> PACKAGING: runPending 选中执行器 (CAS)
    PENDING --> FAILED: 员工未发布/版本无效/协议不兼容/管理态拒绝
    PENDING --> CANCELED: 用户取消(未下发)

    PACKAGING --> DISPATCHED: 准入事务 admit (CAS+行锁)
    PACKAGING --> PENDING: 打包临时失败 retryPackaging / 补偿 >5min
    PACKAGING --> FAILED: 配置错误 / 重试耗尽 / 准入拒绝
    PACKAGING --> CANCELED: 用户取消

    DISPATCHED --> ACKED: TASK_ACK
    DISPATCHED --> RUNNING: TASK_PROGRESS(跳过ACK)
    DISPATCHED --> PENDING: TASK_BUSY / 执行器故障改派
    DISPATCHED --> TIMEOUT: 补偿 >2min 未ACK
    ACKED --> RUNNING: TASK_PROGRESS
    ACKED --> PENDING: 执行器故障改派
    RUNNING --> PENDING: 执行器故障改派 (failureCategory)

    ACKED --> TIMEOUT: onTimeout
    RUNNING --> TIMEOUT: onTimeout / 定时任务 >60min
    RUNNING --> SUCCEEDED: TASK_RESULT success
    RUNNING --> FAILED: TASK_RESULT fail / 协议拒绝
    ACKED --> SUCCEEDED: TASK_RESULT
    ACKED --> FAILED: TASK_RESULT

    DISPATCHED --> PAUSING: 用户暂停 / 带停止的取消
    ACKED --> PAUSING: 用户暂停 / 带停止的取消
    RUNNING --> PAUSING: 用户暂停 / 带停止的取消
    PAUSING --> PAUSED: TASK_PAUSED / 暂停中完成
    PAUSING --> PAUSE_FAILED: 暂停失败 / 补偿 >2min
    PAUSE_FAILED --> PAUSING: 重试暂停
    PAUSE_FAILED --> PAUSED: 迟到的 TASK_PAUSED
    PAUSE_FAILED --> CANCELED: 执行器已释放(补偿)
    PAUSING --> CANCELED: 取消请求 + 执行器确认停止
    PAUSED --> CANCELED: 继续执行时隔离旧行(新行 RESUME)

    SUCCEEDED --> [*]
    FAILED --> [*]
    TIMEOUT --> [*]
    CANCELED --> [*]
```

## 2. 主流程时序图（指派 → 派发 → 执行 → 结果 → 交接）
```mermaid
sequenceDiagram
    autonumber
    actor U as 用户/系统
    participant WS as WorkitemService
    participant L as DispatchAssignmentListener
    participant DS as DispatchService
    participant R as Redis
    participant SEL as ExecutorSelector
    participant PK as Assembler+TaskPackager
    participant OSS as OSS
    participant AD as DispatchAdmissionService
    participant DB as MySQL(dispatch)
    participant T as WsDispatchTransport
    participant N as 其他节点
    participant EX as 执行器 daemon
    participant RC as DispatchResultCoordinator
    participant H as HandoffService

    U->>WS: 指派工单给数字员工
    WS->>DB: 更新 assignee (事务)
    WS-->>L: WorkitemAssignedEvent (AFTER_COMMIT, @Async)
    L->>DS: enqueueAssignment
    DS->>DB: INSERT dispatch PENDING (唯一幂等键)
    L->>DS: runPending(id)
    DS->>R: tryLock dispatch:lock:{id} (30s)
    DS->>DB: 读行, 确认 PENDING, 校验员工/版本/管理态
    DS->>R: tryLock dispatch:agent-capacity:{agentId} (10s)
    DS->>SEL: select(agentId, preferred, features)
    SEL->>R: SMEMBERS agent:execs:{agentId}
    SEL->>DB: 已占用容量
    SEL->>R: INCR 轮询游标
    SEL-->>DS: executorId
    DS->>DB: CAS PENDING→PACKAGING
    DS->>R: 释放容量锁
    DS->>PK: assemble + build (zip, 签名)
    PK->>OSS: PUT {tenant}/{workitem}/{dispatch}.zip + 预签名
    DS->>AD: admit (REQUIRES_NEW)
    AD->>DB: 锁 工单→员工→SDLC, 复查, CAS PACKAGING→DISPATCHED
    AD-->>DS: ADMITTED
    alt 执行器连在本节点
        DS->>T: dispatch
        T->>EX: TASK_DISPATCH (downloadUrl...)
    else 连在其他节点
        T->>R: PUBLISH node:dispatch:broadcast
        R->>N: 订阅转发
        N->>EX: TASK_DISPATCH
    end
    DS->>R: 释放 dispatch 锁
    EX->>T: TASK_ACK
    T->>DS: onAck: DISPATCHED→ACKED
    EX->>OSS: 下载任务包
    loop 执行中
        EX->>T: TASK_PROGRESS / 运行事件
        T->>DS: onProgress: →RUNNING, 记录事件
    end
    EX->>RC: TASK_RESULT (resultId, checkpoint, handoff?)
    RC->>DB: 查重放 / 锁行 / 校验执行器与回执
    RC->>DS: onResult → SUCCEEDED/FAILED
    opt 带 handoff
        RC->>H: handle(to, toType)
        H->>DB: 锁工单, 改 SDLC/assignee, enqueueHandoff
        H-->>DS: runPendingAfterCommit(新派发)
    end
    RC->>DB: 持久化决议 (ACK 内容)
    RC-->>EX: 结果确认 + TASK_HANDOFF_RESULT
    DS->>DS: drainPending(agentId) 排下一个 PENDING
```

## 3. 异常与自愈时序图
```mermaid
sequenceDiagram
    autonumber
    participant EX as 执行器
    participant DS as DispatchService
    participant RC as DispatchResultCoordinator
    participant REC as DispatchRecoveryService
    participant C as DispatchCompensationTask(30s)
    participant DB as MySQL

    Note over EX,DB: A. 执行器满载
    EX->>DS: TASK_BUSY
    DS->>DB: DISPATCHED→PENDING
    DS->>REC: waiting(EXECUTOR_AT_CAPACITY, 2s)

    Note over EX,DB: B. 执行器自身故障 → 改派
    EX->>RC: TASK_RESULT(fail, failureCategory=执行器类)
    RC->>DS: onExecutorUnavailableResult
    DS->>DB: 标记 provider 不可用, ACTIVE→PENDING
    RC->>DS: runPending (换执行器)

    Note over EX,DB: C. 打包临时失败
    DS->>REC: retryPackaging (退避 base×2^n)
    REC->>DB: PACKAGING→PENDING, next_retry_at

    Note over C,DB: D. 补偿扫描(全局 Redis 锁)
    C->>DB: listStuck
    C->>DS: PENDING>1m → runPending
    C->>REC: PACKAGING>5m → retryPackaging / FAILED
    C->>DS: DISPATCHED>2m 未ACK → TIMEOUT
    C->>DB: PAUSING>2m → PAUSE_FAILED / CANCELED
    C->>DS: ACKED/RUNNING>60m → 按执行器清单对账(工单) / TIMEOUT(定时)

    Note over EX,DB: E. 暂停 / 取消
    DS->>DB: RUNNING→PAUSING
    DS->>EX: 暂停/停止指令
    alt 执行器确认暂停
        EX->>DS: TASK_PAUSED → PAUSED
    else 暂停中刚好完成
        EX->>RC: TASK_RESULT → PAUSED(COMPLETED_WHILE_PAUSING)
    else 取消请求
        EX->>REC: 停止确认 onStopped → CANCELED
    end
```
