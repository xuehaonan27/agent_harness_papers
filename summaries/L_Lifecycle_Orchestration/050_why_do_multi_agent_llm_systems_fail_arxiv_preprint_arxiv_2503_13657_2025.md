# Why Do Multi-Agent LLM Systems Fail?

## 原 PDF 链接

https://arxiv.org/pdf/2503.13657

## 核心一句话

这篇论文把多 Agent LLM 系统的失败从“模型不够强”的笼统解释，拆成可标注、可统计、可用于调试的 14 类生命周期失败模式，并用 MAST-Data 证明很多失败来自系统设计、角色协作和验证机制。

## 解决的问题/系统目标

多 Agent 系统常被期待通过分工、讨论、并行和角色专业化提升性能，但在真实 benchmark 上相对单 Agent 或 best-of-N 的收益并不稳定。作者要回答的问题是：MAS 为什么失败，失败发生在执行前设计、执行中协作，还是执行后验证阶段。

论文目标不是提出一个新 agent 框架，而是建立诊断工具：构造 MAST failure taxonomy 和 1642 条跨 7 个 MAS 框架的 MAST-Data，让研究者能系统比较 ChatDev、MetaGPT、AG2 MathChat、Magentic-One、OpenManus、HyperAgent、AppWorld 等系统的失败分布。

## 核心思想

MAS 失败应作为系统级运行轨迹来分析。一个 agent 被定义为带有 prompt specification、conversation trace 和环境交互能力的实体；MAS 则是通过 orchestration 让多个 agent 交互的集合。因此失败不是只看最终答案，而要看 agent 之间的职责、消息、状态、工具动作和终止判断如何共同导致结果偏离目标。

MAST 将失败分为三大类：系统设计问题、agent 间失配、任务验证问题。这个划分非常适合生命周期视角：执行前的角色和任务规格会影响执行中行为；执行中的信息流失配会导致局部错误扩散；执行后的弱验证或过早终止会让错误进入最终输出。

## 方法/架构/算法精华

作者先用 Grounded Theory 从 150 条 MAS traces 中做开放编码，由 6 名专家归纳失败现象，再通过多轮 inter-annotator agreement 精炼定义，最终 Cohen's kappa 达到 0.88。之后使用 OpenAI o1 作为 LLM-as-a-judge，输入 trace、MAST 定义和 few-shot 标注样例，扩展标注到 1642 条轨迹。few-shot 版本 LLM 标注器对人工标注的 accuracy 为 0.94，kappa 为 0.77。

14 个失败模式包括：不遵守任务规格、不遵守角色规格、步骤重复、丢失对话历史、不知道终止条件、对话重置、不请求澄清、任务偏航、信息隐瞒、忽略其他 agent 输入、推理与动作不一致、过早终止、没有或不完整验证、错误验证。

三个关键洞见是：第一，系统设计会在同一底层模型下显著改变成功率，因此不能把 MAS 失败简单归因于 LLM 能力。第二，agent 间失配不是仅靠消息格式标准化就能解决，很多问题来自 agent 无法推断其他 agent 的信息需求。第三，当前 verifier 往往只做编译、格式、TODO 等浅层检查，缺少面向任务目标的多层验证。

## 实验与发现

MAST-Data 覆盖 coding、math、general agent 任务，并比较 GPT-4/4o、Claude 3.7 Sonnet、Qwen2.5、CodeLlama 等模型。论文报告多个 SOTA 开源 MAS 在分析任务上仍有 41% 到 86.7% 的失败率，说明多 Agent 框架的可靠性远未解决。

不同系统有不同失败剖面。OpenManus 更容易步骤重复，AppWorld 更容易过早终止，HyperAgent 需要处理重复和错误验证。MetaGPT 相比 ChatDev 在系统设计和 agent 间协作失败上更少，但任务验证失败更多；这说明 SOP 式工作流可以提升规格和协作稳定性，但不自动带来强验证。

干预实验显示，MAST 可以作为开发工具。AG2 MathChat 中，增强 prompt 的验证段落能把 GPT-4 的 GSM-Plus 准确率从 84.75% 提升到 89.75%；ChatDev 中，改进角色层级和验证提示可提升 ProgramDev-v0，拓扑改造从 25.0% 提到 40.6%。但这些改动不能彻底解决所有失败，说明需要更结构化的通信、状态、置信度和验证基础设施。

## 局限/适用边界

MAST 是经验归纳的第一版 taxonomy，不声称穷尽所有 MAS 失败。标注依赖 trace 可观察性，如果框架不保存完整消息、状态和工具调用，根因分析会受限。LLM-as-a-judge 虽然与人工标注一致性较高，但仍可能漏掉复杂因果链或把表面症状当根因。

实验主要覆盖 coding、math 和 general benchmark，不能直接代表所有生产型多 Agent 系统。论文也表明 prompt 或拓扑干预的收益不稳定，具体效果受模型、任务和框架结构共同影响。

## 对 Agent Harness Engineering 的启发

Harness 需要把失败诊断设计成一等能力。每个 agent run 都应记录角色规格、任务规格、消息传递、工具动作、状态变更、验证证据和终止原因，否则无法定位失败属于规格、协作还是验证。

多 Agent 编排不能只靠“多个角色对话”。需要显式的角色权限、handoff contract、澄清机制、共享状态、终止 gate 和高层目标验证。尤其要把 verifier 从最终格式检查提升为多层质量控制：低层编译/测试，中层 artifact contract，高层任务目标覆盖。

对 Agent Harness Engineering 最直接的工程结论是：在加 agent 之前，先定义失败 taxonomy 和边界 eval。MAS 的价值不在 agent 数量，而在可审计的组织结构、可追踪的信息流和可执行的验证闭环。
