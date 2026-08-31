# 实时语音、LLM 与云服务选型

> 版本：v0.1
> 价格快照：2026-08-31
> 说明：价格、免费额度、模型版本和开放范围会变化，上线前必须以控制台为准。

## 1. 选型结论

### MVP 推荐

| 能力 | 推荐服务 |
|---|---|
| 实时语音 | 阿里云 `qwen3-omni-flash-realtime` |
| Subagent | 阿里云 `qwen3-max` |
| 低成本分类/总结 | 阿里云低成本 Flash/Mini 模型 |
| 对象存储 | 与服务器同云厂商的 OSS |
| 服务器 | 国内 4 核 4GB 活动实例 |
| 邮件 | 云厂商邮件推送或事务邮件服务 |

选择理由：

- 国内设备访问稳定。
- 实时语音支持 WebSocket、WebRTC 和双工打断模式。
- 语音与文本模型可使用同一账户和数据区域。
- 价格低于或接近国际实时语音方案。
- 你的语音模型与 Subagent 本来就应该解耦，因此实时语音模型不支持 Function Calling 不是阻塞项。

### 备选

- 中文语音体验优先：豆包实时语音 + Doubao Seed 2.1 Turbo。
- 全球化和工具生态优先：OpenAI Realtime Mini + GPT 中档文本模型。
- 原生多模态和 Google 生态：Gemini Live + Gemini Flash。
- 极致压低 Subagent 成本：实时语音保持阿里云，异步任务使用 DeepSeek V4 Flash。

## 2. “全双工”的能力分级

| 等级 | 能力 | 示例 |
|---|---|---|
| L0 | 录音后回答 | ASR + LLM + TTS |
| L1 | 播放时可按键停止 | 半双工产品 |
| L2 | 持续收音、检测插话并停止回答 | Barge-in |
| L3 | 模型在说话时持续理解用户语音 | 原生全双工 |
| L4 | 同时理解语音、环境和视频并主动交互 | 原生音视频全双工 |

大部分公开 Realtime API 可以做到 L2。ByteDance 的 Seeduplex 官方定义为 L3，但公开页面主要说明已在豆包 App 部署，未提供可直接用于本项目的标准公开价格和接入承诺。采购前不能假设其 API 已普遍开放。

## 3. 实时语音平台比较

### 3.1 阿里云百炼

候选模型：

- `qwen3-omni-flash-realtime`
- `qwen-omni-turbo-realtime`
- 更高质量的 Omni Plus Realtime

能力：

- 音频输入、文本和音频输出。
- WebSocket、WebRTC 和 AOQ 接入。
- VAD 和语音打断。
- 北京和新加坡地域。
- 可同时取得转写和生成音频。

限制：

- `qwen3-omni-flash-realtime` 当前不支持 Function Calling。
- ESP32 无法直接使用移动端 AOQ SDK，需要通过自己的 Voice Gateway。
- WebSocket 路径的 AEC 需要自行解决。

公开单价快照：

- 音频输入：18.9 元/百万 Token。
- 文本+音频输出：75.1 元/百万 Token。

资料：

- https://help.aliyun.com/zh/model-studio/qwen3-omni-flash-realtime
- https://help.aliyun.com/zh/model-studio/realtime

### 3.2 火山引擎

候选：

- Doubao Realtime Voice。
- Doubao Seed 2.1 Turbo。
- Doubao Seed Evolving。

能力：

- 中文语音自然度和产品生态强。
- 实时语音、ASR、TTS、RTC 和 Agent 平台覆盖完整。
- 输入音频约 6.25 Token/秒，输出音频约 25 Token/秒。

限制：

- 产品线和计费入口较多，需要确认使用的是端到端模型还是 ASR+LLM+TTS。
- Seeduplex 原生全双工的公开 API 可用性需要商务或控制台确认。

公开单价快照：

- Doubao 实时语音：输入、输出均约 80 元/百万 Token。
- Seed 2.1 Turbo：输入 3 元/百万 Token，输出 15 元/百万 Token。

资料：

- https://www.volcengine.com/docs/6561/1359370
- https://www.volcengine.com/docs/82379/1099320
- https://seed.bytedance.com/en/seeduplex

### 3.3 OpenAI

候选：

- `gpt-realtime-2.1-mini`
- `gpt-realtime-2.1`
- 低成本文本模型用于 Subagent。

能力：

- WebSocket、WebRTC 和 SIP。
- Function Calling。
- 语音打断和成熟的 Realtime 事件协议。
- 英文和全球化生态强。

限制：

- 国内网络和支付复杂。
- 美元计价。
- 对话历史会成为后续轮次输入，需要控制长会话成本。

公开单价快照：

- Realtime Mini 音频输入：10 美元/百万 Token。
- Realtime Mini 音频输出：20 美元/百万 Token。

资料：

- https://developers.openai.com/api/docs/models/gpt-realtime-2.1-mini
- https://developers.openai.com/api/docs/pricing

### 3.4 Google Gemini

候选：

- Gemini Live Native Audio。
- Gemini Flash Lite 用于异步任务。

能力：

- 原生音频和视频。
- Function Calling、搜索和多模态能力。
- 支持打断和会话恢复。

限制：

- 国内网络接入复杂。
- 长会话历史可能重复计费。
- Preview 与稳定版本行为需要区分。

公开单价参考：

- 音频输入约 3 美元/百万 Token。
- 音频输出约 12 美元/百万 Token。

资料：

- https://ai.google.dev/gemini-api/docs/live-api
- https://ai.google.dev/gemini-api/docs/pricing

## 4. Subagent 模型比较

### Qwen3 Max

适合：

- 中文任务。
- 结构化输出。
- 常规搜索、整理和报告。
- 希望与实时语音统一供应商。

估算价格：

- 短上下文输入约 2.5 元/百万 Token。
- 输出约 10 元/百万 Token。

### Doubao Seed 2.1 Turbo

适合：

- 复杂中文任务。
- 平衡质量和成本。
- 火山生态和联网能力。

估算价格：

- 输入 3 元/百万 Token。
- 输出 15 元/百万 Token。

### DeepSeek V4 Flash

适合：

- 高调用量低成本 Agent。
- 代码和通用推理。
- OpenAI/Anthropic 兼容接口迁移。

限制：

- 存在峰谷价格。
- 需要针对工具调用和长任务做稳定性评测。
- 不建议仅凭榜单替换生产模型。

资料：

- https://api-docs.deepseek.com/quick_start/pricing

### 国际模型

OpenAI、Gemini 或其他高能力模型适合作为困难任务回退，而不是每个任务默认调用。路由前应做复杂度判断，且单任务最多升级一次。

## 5. 推荐的模型路由

```text
实时对话
  -> qwen3-omni-flash-realtime

显式“记一下”
  -> 转写 + 低成本摘要模型

简单问题
  -> 低成本文本模型

普通 Subagent
  -> qwen3-max

代码/复杂研究
  -> qwen3-max 或 DeepSeek V4

高难任务失败
  -> 允许一次高能力模型回退
```

## 6. 云服务器选项

### 国内节点

优点：

- 设备访问稳定、延迟低。
- 国内对象存储和短信邮件集成方便。

缺点：

- 面向公网域名提供服务通常需要备案。
- 调用部分国际模型不方便。

建议：

- MVP 使用 4 核 4GB、60GB SSD、5Mbps 以上。
- 新用户活动常见约 99～199 元/年。
- 续费前核对常规价格。

### 香港或新加坡

优点：

- 通常无需中国大陆 ICP 备案。
- 连接国际模型方便。

缺点：

- 国内访问延迟和稳定性取决于线路。
- 同配置通常贵于国内活动机。

适合需要同时访问国内外模型的实验环境。

### PaaS

Railway、Render 等适合快速 API 原型，但常驻 Worker、PostgreSQL 和 Redis 分开计费后不一定更便宜。语音 WSS 也需要确认连接时长和出口流量限制。

## 7. 自建模型判断

当前阶段不建议自建实时语音或大模型：

- GPU 月租远高于个人 API 用量。
- 需要处理并发、量化、监控和模型更新。
- 实时语音还需要专门的编解码和低延迟基础设施。

只有满足以下条件才重新评估：

- API 月费持续达到 GPU 成本的 2～3 倍。
- 数据不能离开自有环境。
- 请求规模稳定且可预测。
- 团队有模型服务运维能力。

## 8. 供应商抽象要求

业务层只能依赖内部接口：

```text
RealtimeVoiceProvider
ChatModelProvider
EmbeddingProvider
TranscriptionProvider
SpeechProvider
```

适配器负责：

- 消息格式转换。
- Token 使用量归一化。
- 错误码分类。
- 超时和重试。
- 模型版本固定。
- 供应商特有参数。

业务数据库同时保存内部模型名和实际供应商模型 ID。

## 9. 选型验证计划

使用同一批真实录音比较：

- 安静环境、办公室、街道。
- 普通话、数字、英文缩写和专有名词。
- 1 秒、10 秒、60 秒请求。
- 正常轮次和中途打断。

记录：

- 首字延迟。
- 首音延迟。
- 完成延迟。
- 转写错误率。
- 打断成功率。
- 指令遵循。
- 每分钟真实账单。
- 连接中断和恢复。

至少运行 100 次会话后再锁定供应商。

## 10. 最终建议

1. MVP 使用阿里云百炼统一语音和 Subagent。
2. 保留模型适配层，第二阶段接入豆包做语音 A/B 测试。
3. 复杂任务可选 DeepSeek 或国际模型作为回退。
4. 不把尚未明确公开 API 和价格的 Seeduplex 作为首版依赖。
5. 首版先完成半双工，随后实现服务端打断，再评估真正全双工。
