# The OpenHands Software Agent SDK: A Composable and Extensible Foundation for Production Agents

## 原 PDF 链接

https://arxiv.org/pdf/2511.03690

## 核心一句话

OpenHands Software Agent SDK 将 OpenHands 从单体平台重构为事件溯源、组件不可变、四包组合、可本地/远程切换的生产级软件 agent SDK。

## 解决的问题/系统目标

论文要解决的是生产级软件工程 agent 的系统架构问题。早期 OpenHands V0 适合快速原型，但随着 CLI、GUI、GitHub App、评测、runtime、sandbox、LLM 路由等能力增长，单体架构暴露出强耦合、配置漂移、沙箱假设过重、研究和生产代码混杂等问题。

SDK 的目标是提供一个可作为参考架构的 foundation：既能几行代码本地原型，也能迁移到容器化远程执行；既能接入多 LLM 和 MCP 工具，也能支持状态恢复、安全确认、密钥管理、UI 事件流和 benchmark evaluation。

## 核心思想

OpenHands V1 提炼出四条设计原则：

- Optional isolation：默认本地执行，必要时透明切换到 sandbox/remote workspace。
- Stateless by default, one source of truth for state：Agent、Tool、LLM 等组件不可变，唯一可变状态是 conversation state。
- Strict separation of concerns：agent core 与 CLI、GUI、GitHub App、评测应用解耦。
- Two-layer composability：部署层按 SDK/Tools/Workspace/Server 组合；能力层按 typed tools、LLMs、contexts、skills 扩展。

核心思想是把 agent 从“运行中的对象堆”变成“不可变配置 + 事件溯源状态 + 可替换执行后端”。

## 方法/架构/算法精华

SDK 拆成四个 Python 包：

- `openhands.sdk`：Agent、Conversation、LLM、Tool、MCP、事件系统等核心抽象。
- `openhands.tools`：基于 SDK 抽象实现的具体工具。
- `openhands.workspace`：本地、Docker、远程 API 等执行环境。
- `openhands.agent_server`：提供 REST/WebSocket 的远程 agent server。

事件溯源是核心状态模型。所有交互以 immutable events 追加到 EventLog；`ConversationState` 是唯一可变状态，保存 metadata、agent status、统计、确认策略和事件日志。持久化时 metadata 写入 `state.json`，事件按独立 JSON 增量写入，恢复时加载 base state 并回放事件。

事件层级有明确父子结构：基础 `Event` 带 id、timestamp、source 和类型化序列化；LLM-convertible events 可转换进模型上下文；action/observation/message/state-update 等事件共享同一日志。这样工具调用、用户消息、安全确认、状态字段变更和 UI 展示不是散落回调，而是同一条可重放事件链上的不同事件类型。

LLM 抽象通过 LiteLLM 支持 100+ provider，同时兼容 Chat Completions 和 Responses API。SDK 还支持 frontier model 的 reasoning/extended thinking 字段、非原生 function calling 模型的 prompt/regex 工具调用桥接，以及 `RouterLLM` 多模型路由。

工具系统采用 Action-Execution-Observation 模式：LLM 生成 JSON tool call，经 Pydantic Action schema 校验，由 ToolExecutor 执行，再返回结构化 Observation。MCP tools 被转成同样的 Action/Observation；工具注册表让工具 spec 可以跨进程序列化，executor 在运行端恢复。

Agent 被设计为 stateless event processor。它根据 conversation state 逐步发出 message/action/observation 等事件，并通过 callback 流式输出。这使安全分析、用户确认、暂停/恢复、上下文压缩和 UI 更新都能插入同一控制循环。

其他生产能力包括：Condenser 压缩长历史；LocalConversation 本地进程内执行；SecretRegistry 延迟绑定和自动脱敏密钥；SecurityAnalyzer/ConfirmationPolicy 对高风险动作要求确认；Conversation factory 根据 Workspace 类型在本地和远程执行间切换；Agent Server 通过 REST 控制会话、WebSocket 流式传事件。

其中 Condenser 是上下文管理组件，会丢弃或摘要旧事件以控制每步 token；SecretRegistry 把 secret 作为占位符晚绑定到工具执行端，并在 observation 中自动替换为 `<secret-hidden>`；SecurityAnalyzer 给工具调用标低/中/高风险，ConfirmationPolicy 决定是否暂停等待用户批准。这些都是围绕同一 event/action loop 插入的生命周期钩子。

## 实验与发现

生产可靠性：论文比较了 V0 和 V1 在 15 天并行 rollout 中的系统归因错误。V0 为 78.0 errors / 1k conversations，V1 为 30.0 / 1k，下降 61%。V1 消除了 V0 中由跨 pod HTTP、runtime readiness、网络超时等引发的大量基础设施错误。

事件溯源开销：在 433 条 SWE-Bench Verified conversations、39,870 个事件上回放，单事件持久化中位数约 0.20ms，action cycle 持久化中位数约 0.40ms；crash recovery 中位数 7.4ms，P95 14.9ms，最长观察会话约 32.1ms。相对 LLM 调用的秒级延迟，这些开销很小。

能力保持与提升：在 SWE-Bench Verified 上，Claude Sonnet 4 的 V0/V1 均为 68.0%，说明重构未损害基本 agent 能力；Claude Sonnet 4.5 下 V1 为 72.8%，V0 为 64.6%，论文将提升归因于 V1 更自然支持 extended thinking。

多模型评测：SDK 在 issue resolution、greenfield development、frontend development、software testing、information gathering 五类任务上评测 14 个模型，并在 3/5 benchmark 达到 SOTA，另两个接近 SOTA。论文强调单一 SDK harness 让不同模型和任务类别可以统一比较。

## 局限/适用边界

当前实现重点仍是 single-agent conversation。事件架构天然能承载多 agent 事件交错，但多 agent 协调、调度、冲突处理和恢复策略还需要进一步设计。

安全框架比 V0 更强，但不能保证完全安全。LLM-based security analysis 可能受 adversarial prompts 影响，风险分类也可能不一致。多租户场景还需要更完整的安全审计，尤其是共享 LLM key、MCP server、secret registry 和资源限制。

SDK 适合需要生命周期控制、状态恢复、沙箱/远程执行和 UI/评测集成的生产 agent；如果只是单次 prompt 或少量工具调用，完整 SDK 可能过重。

## 对 Agent Harness Engineering 的启发

这篇论文给 Agent Harness Engineering 的启发非常直接：生产 agent 的核心不是 prompt，而是生命周期架构。Agent、LLM、Tool 应是不可变配置；运行时变化必须集中在可持久化、可回放、可审计的 ConversationState 和 EventLog。

Action-Execution-Observation 是软件工程 agent 的稳定边界。工具输入要 typed validation，执行要可替换，输出要能同时服务 LLM、UI、日志和评测。MCP、原生工具、远程工具都应收敛到同一个工具协议。

本地到远程的 workspace abstraction 很关键。开发者应能用同一段 agent 代码先在本地调试，再通过替换 `Workspace` 进入 Docker/remote/container 环境，而不是维护两套 agent 逻辑。

SDK 还把“安全确认、密钥脱敏、暂停恢复、上下文压缩、事件流 UI、benchmark evaluation”都视为 harness 原语。这正是从 research agent 走向 production agent 的分界线。
