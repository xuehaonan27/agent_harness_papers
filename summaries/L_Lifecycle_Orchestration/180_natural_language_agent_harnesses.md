# Natural-Language Agent Harnesses

## 原 PDF 链接

https://arxiv.org/pdf/2603.25723

## 核心一句话

这篇论文把 agent harness 从隐藏在 controller code 里的胶水逻辑，提升为可编辑、可执行、可消融的自然语言策略对象，并用 IHR runtime 将其落实为 agent 调用、handoff、状态更新、验证 gate 和 artifact contract。

## 解决的问题/系统目标

现代 agent 的性能强烈依赖外部 harness：工具暴露、上下文管理、状态存储、恢复、验证、委派和终止条件。但这些逻辑通常混在代码、prompt、parser、脚本和 benchmark adapter 里，难以阅读、迁移、比较和消融。

论文要验证的问题是：一个可复用的 harness pattern 能否表示成 executable natural-language object。为此作者提出 Natural-Language Agent Harnesses 和 Intelligent Harness Runtime。

## 核心思想

NLAH 负责表达 harness policy，IHR 负责共享执行语义，脚本和 adapter 负责精确机制。自然语言不替代所有控制器代码，而是承载那些需要人类读写和实验比较的运行级策略：阶段、角色、状态规则、证据要求、验证规则、恢复规则和停止条件。

这形成一个清晰分工：自然语言写“什么时候创建状态文件、什么时候找 verifier、什么证据允许结束”；代码保留“如何执行命令、如何解析结果、如何沙箱隔离、如何运行 benchmark”。因此 NLAH 是 harness policy layer，而不是普通 prompt。

## 方法/架构/算法精华

NLAH+IHR 有四层。第一层是 base agent，一个最小 LLM loop，唯一外部工具是 terminal，可以读写文件、运行进程、记录事件并启动 child agents。第二层是 runtime policy，把 base agent 变成 IHR，规定如何解释和执行 harness document。第三层是 NLAH，本身是自然语言策略文档。第四层是 deterministic scripts/adapters，用于测试、解析、调用 benchmark 工具和验证 artifact。

IHR 作为 parent orchestrator 执行 NLAH。即便名义上是单 agent harness，也会用 parent 加一个 executor child 来保持“harness control”和“task execution”的边界。多角色或多分支 harness 则启动多个 child agents，并通过 task packet、state file、artifact 和 contract gate 管理 handoff。

handoff 的最小可执行单位是文件和路径，而不是“我告诉了下一个 agent”。论文给出的模式包括：每个 child 收到 `children/<id>/TASK.md` 和可选 NLAH，写回 `children/<id>/RESPONSE.md`；中间状态写到 `STATE_ROOT`，可评测产物写到 `/sa-output/artifacts`；promoted outputs 进入 `artifacts/manifest.json`。后续 agent 必须按路径 reopen 文件，handoff 才算发生。

论文总结了 NLAH 写作原则：先写 task contract；区分 stage 和 mechanism；显式 state 与 evidence；让模块边界可消融；使用简单可执行的条件语言，而不是“be careful”这类不可观察建议。

自然语言/代码边界也很明确：自然语言适合写角色、契约、证据要求、重试策略、验证时机、停止条件；代码仍负责工具执行、sandbox、parser、benchmark adapter、确定性 validator 和日志。NLAH 的输入是任务与策略文档，IHR 的输出是 child-agent 调用、状态文件、artifact、验证记录和最终报告。

## 实验与发现

作者在 SWE Verified、Terminal-Bench 2.0 和 OSWorld 上比较三种实现：原生 code harness、把 NLAH 当普通 prompt、IHR-executed NLAH。IHR-executed NLAH 在多个设置中达到与 code harness 同一量级甚至更高的 performance：Live-SWE 为 73.0，对应 code harness 67.0；OSWorld 为 46.3，对应 code 47.1；MHTBA 为 53.9，对应 code 36.0。

NLAH 显著压缩了静态 harness policy。Live-SWE 的可读 harness 材料从 60.1k code tokens 降到 2.9k NLAH tokens；MHTBA 从 10.5k 降到 0.8k；SeeAct 从 47.5k 降到 1.4k。这说明可复用策略层可以从大量实现细节中抽离出来。

机制审计显示，IHR 能把自然语言策略物化为可观察行为：artifact contract、tool-call success、failed-tool continuation 等指标较高。但主要弱点是 handoff。Parent-child 执行引入边界后，information handoff recall 明显低于直接 prompt。

模块消融中，file-backed state 在 SWE 和 OSWorld 都提升，OSWorld 从 44.4 到 58.3；self-evolution 在 SWE 到 78.8，在 OSWorld 到 52.8；evidence-backed answering 也稳定小幅提升。相反，multi-candidate search 增加大量 agent calls，但在 SWE 上反而下降，说明更多分支不等于更好 harness。

## 局限/适用边界

最大局限是自然语言的不精确。NLAH 中重要约束可能被欠规格化、被不同模型解释不同，或在改写后弱化。因此作者明确保留精确机制在代码中，并强调必须通过运行日志和机制指标验证，而不能只读 NLAH 文本推断行为。

IHR 当前实现有 runtime overhead，model calls、tool calls 和 token 成本常高于专用 code harness。Parent-child 拓扑带来 handoff loss，说明自然语言 harness 要进入生产仍需更强的信息传递、状态压缩和 orchestration reliability。

## 对 Agent Harness Engineering 的启发

这篇论文几乎直接定义了 Agent Harness Engineering 的对象边界：agent loop、tool design、context engineering、workspace、memory/state、validation/stopping、safety/sandbox、observability/replay、retry/recovery、budget control 都应从散落代码中抽象成可审计策略。

最重要的工程启发是把 harness policy 外部化。一个 agent 系统的“如何运行”不应只存在于 controller code，而应有可读、可版本化、可比较、可消融的策略文档，并由 runtime 赋予执行语义。

同时，论文也提醒不要过度自然语言化。Parser、sandbox、validator、benchmark adapter、权限检查等需要确定性的部分仍应在代码中。成熟 harness 应是 NLAH policy 加 deterministic mechanism，而不是二选一。
