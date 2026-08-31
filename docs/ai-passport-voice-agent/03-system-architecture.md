# AI Passport 系统架构设计

> 版本：v0.1
> 更新日期：2026-08-31
> 依赖：[产品需求](./01-product-requirements.md)、[交互设计](./02-interaction-and-ui.md)

## 1. 架构目标

- 设备端保持轻量，不绑定任何模型厂商。
- 语音实时链路和异步任务链路相互隔离。
- 所有用户输入先可靠保存，再触发模型或工具。
- 每项外部操作可审计、可取消、可重试。
- 服务商可替换，业务数据模型保持稳定。
- 单用户低成本启动，并能平滑扩展到多用户。

## 2. 总体架构

```text
AI Passport
  | WSS: 音频帧、设备事件、播放控制
  v
API Gateway / Voice Gateway
  |-- Device Auth
  |-- Session Manager
  |-- Realtime Voice Adapter
  |-- Transcript Persistence
  |
  +--> Intent Router
         |-- Note Service
         |-- Question Service
         `-- Task Service --> Queue --> Subagent Worker --> Tool Sandbox
                                                   |
                                                   +--> Search / Browser
                                                   +--> Documents
                                                   +--> Messaging
                                                   `--> Robot Gateway

PostgreSQL <---- Core Services ----> Object Storage
Redis <--------- Queue / Events ---> Notification Worker
                                      |-- Device Inbox
                                      |-- Email
                                      `-- Lark / WeChat

Scheduler --> Daily Digest --> Notification Worker
Web Console --> API Gateway
```

## 3. 服务边界

### 3.1 API Gateway

职责：

- TLS 终止。
- 设备和用户鉴权。
- REST、WSS 请求路由。
- 限流、请求大小限制和审计入口。
- 统一生成或传播 `trace_id`。

不负责：

- 长时间运行 Agent。
- 保存模型密钥到设备可访问响应。
- 在进程内执行不可信代码。

### 3.2 Voice Gateway

职责：

- 管理设备实时连接。
- 接收 PCM/Opus 音频帧。
- 维护输入和输出抖动缓冲。
- 对接实时语音供应商。
- 将转写、音频输出和打断事件转换为统一协议。
- 记录首包、首字、首音和结束延迟。

### 3.3 Core API

职责：

- 用户、设备、记录、会话和任务 CRUD。
- 意图路由和权限检查。
- 结果收件箱。
- Web 控制台接口。
- 日报查询和发送配置。

### 3.4 Task Orchestrator

职责：

- 将请求拆解成可执行计划。
- 决定工具集合和模型等级。
- 创建持久化任务。
- 控制重试、超时、预算和确认。
- 汇总执行结果。

### 3.5 Worker

职责：

- 从队列领取任务。
- 调用 LLM 和工具。
- 定期续租任务锁。
- 写入阶段进度、产物和审计事件。
- 失败时返回结构化错误。

### 3.6 Tool Sandbox

职责：

- 浏览器、Shell、代码执行和文件转换。
- 使用非 root 容器。
- 每任务独立工作目录。
- CPU、内存、磁盘、网络和时间限制。
- 默认禁止访问宿主机和内部管理网络。

### 3.7 Scheduler

职责：

- 用户时区感知的日报任务。
- 超时任务扫描。
- 过期确认清理。
- 数据保留与删除任务。
- 失败通知重试。

## 4. 通信协议

### 4.1 设备到网关

协议：`WSS`。

建议连接：

```text
wss://api.example.com/v1/device/stream
Authorization: Device <short-lived-token>
X-Device-ID: dev_xxx
X-Firmware-Version: 0.1.0
```

### 4.2 控制消息

使用 JSON 文本帧：

```json
{
  "type": "capture.start",
  "event_id": "evt_01...",
  "capture_id": "cap_01...",
  "seq": 1,
  "timestamp_ms": 1788200000000,
  "audio": {
    "codec": "pcm_s16le",
    "sample_rate": 16000,
    "channels": 1,
    "frame_ms": 20
  }
}
```

常用事件：

- `session.ready`
- `capture.start`
- `capture.end`
- `capture.persisted`
- `transcript.partial`
- `transcript.final`
- `response.start`
- `response.audio`
- `response.cancel`
- `task.created`
- `task.updated`
- `confirmation.required`
- `confirmation.resolve`
- `error`
- `ping` / `pong`

### 4.3 音频帧

MVP 使用二进制帧：

```text
2 bytes  version/type
2 bytes  flags
4 bytes  sequence
8 bytes  timestamp
N bytes  PCM payload
```

要求：

- 序列号单调递增。
- 服务端允许小范围乱序重排。
- 超过窗口的帧记为丢包，不无限等待。
- 控制消息与音频帧共享 `capture_id` 或 `response_id`。

### 4.4 幂等性

- 客户端生成 `capture_id`。
- Core API 为任务生成 `job_id`。
- 外部副作用工具要求 `idempotency_key`。
- 消息消费采用至少一次投递，业务层负责幂等。
- 数据库使用唯一索引阻止重复记录。

## 5. 核心流程

### 5.1 记录想法

```text
按下 OK
-> capture.start
-> 音频流
-> capture.end
-> 对象存储完成
-> 数据库提交
-> capture.persisted
-> ASR final
-> Note 创建
-> 设备显示“已记录”
```

### 5.2 异步任务

```text
转写完成
-> Intent Router
-> Task Created
-> Queue
-> Worker Lease
-> Plan
-> Tool Calls
-> Result Persisted
-> Inbox Event
-> Device / Email Push
```

### 5.3 需要确认的操作

```text
Worker 生成 ActionPlan
-> 状态 waiting_confirmation
-> 发送确认摘要
-> 用户确认
-> 校验计划哈希、有效期和权限
-> 生成一次性执行票据
-> Worker 执行
```

## 6. 部署拓扑

### 6.1 MVP 单机

一台 4 核 4GB Linux 主机：

```text
Docker Compose
├── gateway
├── api
├── worker
├── scheduler
├── postgres
├── redis
└── reverse-proxy
```

对象存储使用云厂商 OSS/COS/TOS，不放在本地容器。

### 6.2 扩展拓扑

- Gateway 无状态化并水平扩容。
- PostgreSQL 使用托管实例。
- Redis 使用托管服务或哨兵。
- Worker 按任务类别分队列和资源池。
- 浏览器和代码执行使用独立节点。
- 日报与通知 Worker 独立限流。

## 7. 可靠性设计

### 7.1 超时

| 操作 | 默认超时 |
|---|---:|
| WSS 握手 | 10 s |
| 音频空闲 | 60 s |
| ASR/实时模型首响应 | 8 s |
| 普通 LLM 调用 | 90 s |
| 单次工具调用 | 120 s |
| 普通 Subagent 任务 | 15 min |
| 浏览器任务 | 20 min |
| 用户确认 | 30 min |

### 7.2 重试

- 网络与 5xx 使用指数退避和抖动。
- 认证、参数错误和策略拒绝不自动重试。
- 有副作用工具仅在确认幂等后重试。
- 每次重试写入 `attempt` 和错误分类。

### 7.3 熔断与降级

- 实时模型异常时退化为 ASR + 文本 LLM + TTS。
- TTS 异常时显示文本并保留结果。
- Subagent 模型异常时任务进入 `retrying`。
- 推送异常不影响日报本体和任务结果状态。

## 8. 可观测性

核心指标：

- 在线设备数、WSS 重连数。
- 音频帧丢失率和缓冲深度。
- 首字、首音、完整响应延迟。
- 每模型输入、输出、缓存 Token。
- 每用户、设备、任务和功能费用。
- 队列深度、等待时间、执行时间。
- 工具成功率、超时率和确认率。
- 日报生成及送达率。

日志字段：

```text
timestamp, level, service, trace_id, user_id_hash,
device_id_hash, session_id, capture_id, job_id,
provider, model, event, latency_ms, error_code
```

禁止记录：

- Wi-Fi 密码。
- 完整 API Key 和访问令牌。
- 原始音频字节。
- 未脱敏私人正文。

## 9. 技术选型建议

| 层 | MVP 建议 |
|---|---|
| API | Python FastAPI 或 TypeScript Fastify |
| 实时连接 | 原生 WebSocket |
| 数据库 | PostgreSQL |
| 队列 | Redis Streams 或 Celery/RQ |
| 对象存储 | OSS/COS/TOS |
| 反向代理 | Caddy 或 Nginx |
| 容器 | Docker Compose |
| 监控 | OpenTelemetry + Prometheus + Grafana |
| 错误追踪 | Sentry |

首版避免引入 Kubernetes、Kafka、微服务网格和自建模型推理集群。

## 10. 架构验收

- 任意服务重启后，已确认保存的录音和任务不丢失。
- 同一事件重复投递 10 次只产生一个业务结果。
- 模型供应商切换不要求升级设备固件。
- Worker 无法访问宿主机 Docker Socket。
- 单个任务超限不会耗尽整个服务资源。
- 设备离线 24 小时后仍能拉取未读结果。
