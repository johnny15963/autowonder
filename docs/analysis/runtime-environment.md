# AutoWonder 运行环境

运行需要三部分：服务端、依赖服务、执行机。

## 1. 服务端（本仓库）

| 项 | 要求 |
| --- | --- |
| 操作系统 | 官方仅支持 Linux x86_64（Windows 可用 WSL2） |
| JDK | 21 |
| Maven | 3.9.9 或更高的 3.x |
| Node.js / npm | v22.22.2 / 10.9.7，Maven 构建时自动下载；单独跑前端开发服务器才需自行安装 |
| Docker + Compose v2 | 启动 MySQL/Redis、构建镜像 |
| 端口 | 后端 7001；`start-local.sh` 开发时前端 3000 |

## 2. 依赖服务

- **MySQL 8**（必需）：新库导入 `docs/autowonder-schema.sql`。
- **Redis**（必需）：官方 compose 使用 7.x。
- **对象存储**（必需）：默认要求阿里云 OSS bucket；非阿里云或本地环境可改用 S3 协议存储（如 MinIO），仅改配置。两者互斥；都不启用时回退内存存储，仅用于测试。见 `docs/autowonder-s3-storage.md`。
- **SLS**（可选）：默认关闭。
- **Anthropic API**（可选）：仅服务端 AI 能力需要。

启动 MySQL 和 Redis：

```bash
docker compose -f docs/community/docker-compose.dependencies.yml up -d --wait
```

宿主机端口为 33060 和 63790。

## 3. 必填配置

模板：`docs/community/application.env.example`。

- `AUTOWONDER_SECRET_MASTER_KEY`：`openssl rand -base64 32`，用于加密库内凭据，丢失后已有密文无法解密，必须备份。
- `AUTOWONDER_JWT_SECRET`：`openssl rand -base64 48`。
- 数据库与 Redis 连接信息。
- OSS 五项：内网 endpoint、公网 endpoint、bucket、AccessKey ID、AccessKey Secret。

## 4. 执行机

| 项 | 要求 |
| --- | --- |
| Node.js | 20 或更高 |
| Agent CLI | 已安装并登录的 Qoder CLI 或 Qoder CLI CN |
| 网络 | 可访问 npm 仓库及服务端 WebSocket `/ws/executor` |

Runtime 为 npm 包 `@alicloud/autowonder`，启动命令从平台「执行器管理」复制。见 `docs/runtime-usage.md`。

## 5. 本地快速体验

```bash
scripts/local-dev.sh init
```

自动编译，用 Docker 启动 MySQL、Redis、MinIO（代替 OSS）和应用，不需要阿里云账号。脚本内写死了 macOS 的 Docker 路径，在 WSL 中可能需调整。启动后访问 `http://localhost:7001/register` 注册首个用户。
