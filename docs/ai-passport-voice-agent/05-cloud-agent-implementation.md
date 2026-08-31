# 云端、Subagent 与每日总结实现方案

> 版本：v0.1
> 更新日期：2026-08-31
> 依赖：[系统架构](./03-system-architecture.md)

## 1. 推荐技术栈

MVP 推荐：

- Python 3.12。
- FastAPI + Uvicorn。
- SQLAlchemy 2 + Alembic。
- PostgreSQL 16。
- Redis 7。
- Dramatiq、Celery 或自研 Redis Streams Worker。
- Pydantic 定义协议和模型输出。
- Docker Compose 部署。
- Caddy 自动管理 HTTPS。

Python 适合 Agent、音频和模型 SDK 生态。若团队主要使用 TypeScript，可替换为 Fastify/NestJS，但任务状态机和安全边界保持不变。

## 2. 代码仓库建议

```text
server/
├── apps/
│   ├── api/
│   ├── voice_gateway/
│   ├── worker/
│   ├── scheduler/
│   └── web/
├── packages/
│   ├── domain/
│   ├── protocol/
│   ├── model_adapters/
│   ├── tool_runtime/
│   ├── observability/
│   └── common/
├── migrations/
├── deploy/
│   ├── compose.yaml
│   ├── caddy/
│   └── monitoring/
└── tests/
```

采用模块化单体起步，不要为了“Agent 架构”过早拆成大量微服务。

## 3. 数据模型

### 3.1 用户与设备

`users`

- `id`
- `timezone`
- `locale`
- `digest_time`
- `retention_policy`
- `created_at`

`devices`

- `id`
- `user_id`
- `name`
- `hardware_revision`
- `firmware_version`
- `credential_version`
- `last_seen_at`
- `status`

### 3.2 会话与记录

`conversations`

- `id`
- `user_id`
- `device_id`
- `started_at`
- `ended_at`
- `summary`
- `provider`
- `model`

`captures`

- `id`
- `conversation_id`
- `object_key`
- `duration_ms`
- `audio_format`
- `sha256`
- `upload_status`
- `transcript`
- `intent`
- `created_at`

### 3.3 任务

`jobs`

- `id`
- `user_id`
- `capture_id`
- `title`
- `request_text`
- `status`
- `risk_level`
- `current_stage`
- `budget_limit`
- `deadline`
- `attempt_count`
- `result_summary`
- `result_object_key`
- `created_at`
- `updated_at`

`job_events`

- `id`
- `job_id`
- `sequence`
- `event_type`
- `payload_json`
- `created_at`

`tool_calls`

- `id`
- `job_id`
- `tool_name`
- `arguments_hash`
- `status`
- `risk_level`
- `idempotency_key`
- `started_at`
- `finished_at`
- `result_ref`
- `error_code`

### 3.4 确认与日报

`confirmations`

- `id`
- `job_id`
- `action_plan_hash`
- `display_summary`
- `expires_at`
- `resolved_at`
- `decision`
- `one_time_ticket_hash`

`daily_digests`

- `id`
- `user_id`
- `local_date`
- `source_cursor_start`
- `source_cursor_end`
- `content_markdown`
- `status`
- `generated_at`
- `sent_at`

唯一约束：

- `(user_id, local_date)` 日报唯一。
- `(job_id, sequence)` 事件唯一。
- `captures.id` 使用客户端生成值并唯一。
- `tool_calls.idempotency_key` 对有副作用工具唯一。

## 4. 实时语音服务

### 4.1 会话生命周期

```text
CONNECTING
-> AUTHENTICATED
-> READY
-> CAPTURING
-> RESPONDING
-> IDLE
-> CLOSING
```

每个会话保存：

- 设备和用户身份。
- 音频格式。
- 模型供应商连接。
- 当前 `capture_id` 和 `response_id`。
- 上下行序列号。
- 最后活动时间。
- 成本累计。

### 4.2 模型适配接口

```python
class RealtimeVoiceProvider(Protocol):
    async def connect(self, config: SessionConfig) -> None: ...
    async def send_audio(self, frame: AudioFrame) -> None: ...
    async def commit_input(self) -> None: ...
    async def cancel_response(self) -> None: ...
    async def events(self) -> AsyncIterator[VoiceEvent]: ...
    async def close(self) -> None: ...
```

统一事件：

- `speech_started`
- `speech_stopped`
- `transcript_delta`
- `transcript_final`
- `audio_delta`
- `response_done`
- `interrupted`
- `usage`
- `provider_error`

供应商私有字段只进入原始审计区，不传播到设备协议。

### 4.3 上下文控制

- 实时会话只保留最近若干轮和短摘要。
- 长期记忆通过检索后以文本注入。
- 每 5～10 分钟或达到阈值时生成会话摘要并开启新连接。
- 不把全部历史音频反复传给模型。
- 任务执行与实时语音上下文分离。

## 5. 意图路由

优先级：

1. 显式口令规则。
2. 用户当前 UI 状态。
3. 低成本结构化分类模型。
4. 不确定时询问用户。

分类输出：

```json
{
  "intent": "note|question|task|confirmation|cancel",
  "confidence": 0.96,
  "title": "比较实时语音平台",
  "requires_agent": true,
  "risk_hint": "none",
  "entities": {}
}
```

约束：

- 分类器无权调用工具。
- 低置信度不得自动执行任务。
- 涉及外部对象、金额、删除、发布时强制提升风险。

## 6. Subagent 执行模型

### 6.1 执行循环

```text
Load Job
-> Build Context
-> Plan
-> Validate Plan
-> Execute One Step
-> Persist Event
-> Observe
-> Continue / Confirm / Finish
```

每一步执行后立即持久化，避免 Worker 崩溃后从头执行。

### 6.2 计划结构

```json
{
  "goal": "比较三种语音服务并生成报告",
  "steps": [
    {
      "id": "step_1",
      "kind": "search",
      "tool": "web_search",
      "risk": "read_only",
      "status": "pending"
    }
  ],
  "expected_artifacts": ["comparison.md"],
  "requires_confirmation": false,
  "max_steps": 12
}
```

### 6.3 模型路由

- 分类和标题：低成本小模型。
- 普通总结：低成本通用模型。
- 复杂研究和规划：中高能力模型。
- 代码任务：代码专用模型或强推理模型。
- 失败时最多升级一次模型，不无限尝试。

### 6.4 上下文构建

只注入任务需要的信息：

- 当前用户请求。
- 已确认的约束。
- 相关记忆检索结果。
- 已执行步骤和结构化结果。
- 剩余预算和允许工具。

不要直接注入全部历史聊天和完整工具日志。

## 7. 工具系统

### 7.1 工具清单

MVP：

- Web 搜索。
- URL 内容读取。
- Markdown 报告生成。
- 邮件发送草稿。

Beta：

- 浏览器自动化。
- 文件转换。
- 日历和任务系统。
- 飞书文档和消息。
- 机器人高层动作。

### 7.2 工具契约

每个工具声明：

- 输入 JSON Schema。
- 输出 JSON Schema。
- 风险等级。
- 是否有副作用。
- 是否支持幂等。
- 默认超时和最大输出。
- 允许访问的网络域。

### 7.3 风险等级

| 等级 | 示例 | 策略 |
|---|---|---|
| R0 | 计算、格式化 | 自动执行 |
| R1 | 搜索、读取公开网页 | 自动执行并记录 |
| R2 | 读取用户私有数据 | 需要既有授权 |
| R3 | 发消息、创建日程、写文档 | 执行前确认 |
| R4 | 删除、付款、发布、部署、物理移动 | 强确认或禁止 |

## 8. 确认机制

确认绑定：

- `job_id`
- `action_plan_hash`
- 参数摘要。
- 用户身份。
- 设备身份。
- 过期时间。

确认后生成一次性票据。若计划、目标或参数变化，旧确认立即失效。

不能使用“确认继续”授权后续任意操作。

## 9. 每日总结

### 9.1 调度

每分钟扫描接下来应执行的用户，不为每个用户创建独立系统 Cron。

使用用户时区计算：

```text
[local_date 00:00:00, next_date 00:00:00)
```

处理夏令时和重复调度，通过 `(user_id, local_date)` 唯一键保证幂等。

### 9.2 数据输入

- 当日记录和问答。
- 当日创建或更新的任务。
- 完成结果。
- 待确认和失败事项。
- 用户明确标记的重要内容。

### 9.3 结构化生成

模型先输出 JSON：

```json
{
  "highlights": [],
  "ideas": [],
  "decisions": [],
  "completed_tasks": [],
  "pending_tasks": [],
  "follow_ups": []
}
```

服务端校验后再渲染 Markdown/HTML。禁止直接信任模型输出的收件人、链接和任务状态。

### 9.4 发送

1. 保存日报。
2. 渲染邮件。
3. 生成发送幂等键。
4. 调用渠道。
5. 保存渠道回执。
6. 失败按 1、5、30 分钟退避重试。

## 10. API 草案

```text
POST   /v1/device/token
GET    /v1/device/inbox
POST   /v1/captures
GET    /v1/captures/{id}
GET    /v1/jobs
GET    /v1/jobs/{id}
POST   /v1/jobs/{id}/cancel
POST   /v1/confirmations/{id}/resolve
GET    /v1/digests
GET    /v1/digests/{date}
PATCH  /v1/settings
WS     /v1/device/stream
```

## 11. 队列设计

建议队列：

- `job.default`
- `job.research`
- `job.browser`
- `job.code`
- `notification`
- `digest`
- `maintenance`

任务消息只放 ID 和路由信息，正文从数据库读取，避免 Redis 成为事实来源。

Worker 领取任务时使用租约：

- 租约超时可被其他 Worker 接管。
- Worker 定期续租。
- 完成写入必须校验任务版本。
- 已取消任务不得继续调用工具。

## 12. 成本控制

每个任务配置：

- 最大输入 Token。
- 最大输出 Token。
- 最大步骤数。
- 最大工具调用数。
- 最大墙钟时间。
- 最大预计费用。

达到 80% 预算时要求 Agent 收敛并生成当前结果；超过预算时停止并返回部分结果。

日报和异步非紧急任务可使用 Batch 或低峰价格。

## 13. 测试策略

### 单元测试

- 状态转换。
- 风险分类。
- 幂等键。
- 费用计算。
- 日报时间窗口。
- 模型输出 Schema 校验。

### 集成测试

- 模型供应商模拟器。
- 队列重投。
- 数据库死锁与事务回滚。
- 对象存储失败。
- 邮件重复发送保护。
- Token 过期刷新。

### 端到端测试

- 设备录音到日报送达。
- 网络中断恢复。
- Worker 执行中重启。
- 用户确认过期。
- 高风险工具被阻止。
- 模型服务降级切换。

## 14. 生产运行手册

- 每日自动备份 PostgreSQL。
- 每周验证备份恢复。
- Redis 不作为唯一持久化。
- 每月核对模型账单与内部计量。
- 模型价格或版本改变前进行回归测试。
- 供应商故障时切换降级链路。
- 密钥轮换不要求设备升级。
