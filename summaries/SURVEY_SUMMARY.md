# Agent Harness Engineering: A Survey 总结

**原 PDF 链接**：[50714_Agent_Harness_Engineerin.pdf](../50714_Agent_Harness_Engineerin.pdf)

## 核心论点

这篇 survey 的核心主张是：对长程 LLM agent 来说，真实性能瓶颈不再只是模型能力，而是包裹模型的 agent harness。所谓 harness，指围绕模型调用构建的一整套执行、工具、上下文、编排、观测、评测和治理基础设施。论文用“binding constraint thesis”概括这一点：在相近 frontier model 之间，benchmark 方差可能被 harness 设计显著驱动，甚至超过模型本身升级带来的收益。

论文给出的证据路径很清晰：一些近期系统在不改模型权重的情况下，仅通过 edit-tool 格式、system prompt 重构、中间件上下文注入、自检 hook 或自动 harness 搜索，就能在 coding/terminal benchmark 上取得大幅提升。这说明 agent 不是“模型加 prompt”这么简单，而是一个闭环控制系统；模型只是控制器中的一个组件。

## 三阶段工程演化

论文把 2022 到 2026 年的 agent 工程分成三个阶段。

第一阶段是 prompt engineering，主要优化单次模型调用的文本输入：指令、few-shot、reasoning template 和输出格式。

第二阶段是 context engineering，问题从“写什么 prompt”变成“每一步让模型看到什么信息”。这包括检索、压缩、工具结果筛选、上下文窗口管理、prompt caching 和长期记忆。

第三阶段是 harness engineering，边界进一步扩大到状态、工具、执行环境、反馈、自检、权限、审计和恢复机制。它包含 prompt 与 context 工程，但关注的是长期任务能否被可靠执行、验证和治理。

## ETCLOVG 七层 taxonomy

论文提出 ETCLOVG 七层分类，是全篇最重要的结构化贡献。

**E: Execution Environment and Sandbox**  
定义 agent 动作在哪里执行，以及执行边界是什么。论文强调 sandbox 在 agent 时代有三重作用：安全边界、可复现实验/训练的 reset 机制，以及允许 agent 在有限区域内自主行动的 liveness 机制。它整理了 managed sandboxes、computer-use environments、code sandboxes、framework-integrated runtimes、browser eval environments、OS-level permission sandboxes 和 sandbox abstraction layers。关键结论是：sandbox 选择应由 threat model、任务 fidelity、启动成本和可移植性共同决定。

**T: Tool Interface and Protocol**  
定义 agent 如何发现、描述、选择和调用外部能力。MCP、A2A、function calling、OpenAPI 和 AGENTS.md 分别位于不同集成边界：模型到函数、agent 到外部能力、agent 到 agent、agent 到 repo/env。论文反复强调“工具越多越好”是错误直觉；大工具菜单会增加 token 开销、规划熵和攻击面。工具层的核心问题是工具描述质量、动态检索、候选裁剪、会话状态和大规模工具库路由。

**C: Context and Memory Management**  
处理模型在每一步看到什么，以及状态如何跨 turn、session 和长期任务保存。论文区分 short-term active context、mid-term session state 和 long-term memory。短期层关注 system prompt、token-efficient tool design、progressive disclosure 和 KV-cache-aware serialization；中期层包括 notes 文件、任务状态外部化和 cross-run injection；长期层覆盖 MemGPT、Generative Agents、MemoryBank、Mem0、A-MEM、Hindsight、Honcho 和 collective memory。核心难点是 context rot 与 context drift：长上下文并不保证更好记忆，压缩和检索也会逐步扭曲任务状态。

**L: Lifecycle and Orchestration**  
关注 agent 如何跨多次模型调用、工具调用、失败、重试和交接推进任务。论文把编排分成 single-agent inner loop、multi-agent orchestration 和 full lifecycle pipeline。ReAct 是基本循环，AutoGen、LangGraph、DeepAgents 等体现多 agent/图式编排，而 Vibe Kanban、Symphony、GitHub Agentic Workflows 等把 agent 放入从 issue 到 PR 的完整生命周期。这里的关键不是“多 agent 更高级”，而是状态管理、恢复、任务拆分和停止条件是否可靠。

**O: Observability and Operations**  
这是论文有意识提升为独立层的部分，而不是 lifecycle 的副作用。它覆盖 trace、span、token/cost、latency、tool call、环境状态、失败模式和认知可观测性。论文将 Langfuse、Phoenix、OpenTelemetry/OpenLLMetry、AgentSight、AgentOps、Watson、AgentLens、FrugalGPT、GPTCache、QC-Opt、SentinelAgent、AgentFixer 等放在同一运维视角下。重要观点是：observability 与 evaluation 必须闭环，否则团队只能看到 agent 做了什么，却不能系统判断对错和改进方向。

**V: Verification and Evaluation**  
论文将评测定义为 task-to-feedback lifecycle，而不是 leaderboard。五个阶段分别是：任务与 benchmark grounding、pre-execution readiness、controlled execution and trace capture、multi-level judgement and failure attribution、continuous regression and deployment feedback。它特别强调 readiness：环境、工具、上下文、权限、预算和 grader 必须可复现，否则失败无法归因。好的 agent eval 不只给最终分数，还要判断 outcome、trajectory 和 evaluator 本身是否可信。

**G: Governance and Security**  
治理层约束 agent 在什么身份、权限和策略下行动。它覆盖 permission models、identity delegation、lifecycle hooks、component hardening、declarative constitutions 和 audit infrastructure。论文指出当前真实系统普遍缺少完整的信息流控制、身份管理和形式验证。安全不是单个 guardrail，而是权限、hook、模型硬化、工具签名、审计和人类审批共同组成的 defense-in-depth。

## 关键交叉张力

论文最有价值的部分不只是分类，而是指出层与层之间的耦合。

第一是 cost-quality-speed trilemma。更强 sandbox、更深评测、更完整 trace 和更严格治理会提高安全与质量，但带来成本和延迟。生产系统必须决定哪些检查同步执行，哪些异步回归，哪些风险值得高成本恢复。

第二是 capability-control tradeoff。暴露更多工具、记忆和权限能提升能力，但也扩大选择错误、prompt injection、数据泄漏和权限滥用风险。能力和控制不是先后问题，而是同一设计轴的两端。

第三是 harness coupling problem。工具 schema 会占用上下文并改变模型行为；sandbox 配置会影响 benchmark 分数；observability trace 若不记录身份和权限，就不能成为治理证据；evaluation 奖励某些行为会反过来塑造 orchestration。局部优化可能让全系统更差，因此 harness 变更必须作为系统变更测试。

第四是从 framework 到 platform 的迁移。早期 agent framework 提供 agent、tool、memory 和 loop；成熟 agent platform 还要提供 durable workspace、managed sandbox、identity、billing、observability、eval、governance 和 human handoff。问题从“如何写一个 agent”变成“如何运营一组可审计、可恢复、可回滚的 agent”。

## 开放问题

论文最后提出五个核心研究方向。

第一，执行环境要同时 harden 和 scale。需要统一的 sandbox 安全评测、成本模型和跨 self-hosted/cloud/hybrid 的可移植抽象。

第二，长程 agent 的状态维护应被视为 state estimation。未来需要不确定性感知摘要、事实 provenance、staleness 标记、矛盾处理和从 durable artifact 恢复状态的机制。

第三，失败诊断必须 trace-native。最终 pass/fail 不足以解释失败，应从 spans、tool calls、context snapshots、retry、成本和环境状态中自动生成归因与回归测试。

第四，需要跨 agent、tool、human 的标准 handoff contract。交接不应只是文本摘要，还要包含意图、约束、权限、证据、预算、风险、未解决决策和责任边界。

第五，harness 要能随模型进步而简化。每个 scaffold 都隐含“模型做不到某件事”的假设；模型升级后，这些假设可能过期。未来需要 harness A/B、shadow mode、模块 ablation 和自动 harness optimization，避免堆砌过时控制逻辑。

## 专业评价

这篇 survey 的贡献不在于提出新算法，而在于把分散在 agent 工程实践、benchmark、observability、security 和 runtime 中的知识统一成系统工程语言。它最大的优点是把 Observability 和 Governance 从“附属 hook”提升为独立层，这符合生产系统真实分工。另一个重要贡献是明确指出 harness 是闭环控制系统，因此不能用单模型能力或单 benchmark 分数解释 agent 可靠性。

不足也很明显。论文语料偏 GitHub 可见、英文、coding-agent 和 2024 到 2026 年的工程生态，闭源生产系统和非编码 agent 覆盖不足。ETCLOVG 目前更像 descriptive taxonomy，而不是能直接指导架构决策的 normative framework。下一步若能为每层给出可量化指标、设计检查表、标准接口和最小可用 reference architecture，会更有工程落地价值。

总体上，这篇 survey 可以看作 agent 工程从“模型应用开发”走向“可靠系统工程”的宣言。它的核心启发是：不要把 agent 失败简单归因于模型不够强，而要追问 harness 的每一层如何塑造、限制、观测、评估和治理模型行为。

