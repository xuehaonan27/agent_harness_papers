# Where LLM Agents Fail and How They can Learn From Failures

- 原 PDF 链接：[`papers/V_Verification_Evaluation/252_where_llm_agents_fail_and_how_they_can_learn_from_failures.pdf`](../../papers/V_Verification_Evaluation/252_where_llm_agents_fail_and_how_they_can_learn_from_failures.pdf)
- 核心一句话：这篇论文把 agent 失败建模为跨 memory、reflection、planning、action 和 system 的因果传播问题，并用 AgentDebug 定位最早 root-cause error 生成反馈，提升失败恢复能力。

## 解决的问题/评测对象

论文评测对象是单 agent 在 ALFWorld、GAIA、WebShop 等环境中的失败轨迹、错误定位能力和失败后恢复能力。现有失败分析多停留在错误类型枚举或案例描述，缺少能追溯 root cause 并指导 agent 重新执行的标准化 benchmark 和调试框架。作者关注的核心现象是 error propagation：早期一个错误会污染后续记忆、反思、计划和动作，最终导致长程任务失败。

## 核心思想

作者提出 AgentErrorTaxonomy、AgentErrorBench 和 AgentDebug 三件套。Taxonomy 给出模块化错误语言；Benchmark 提供人工标注 root-cause 失败轨迹；AgentDebug 先按模块分析每步错误，再找最早导致最终失败的 critical error，最后从该步骤开始带反馈 re-rollout，而不是盲目重试整条轨迹。

## 方法/指标/基准设计精华

AgentErrorTaxonomy 有五个模块：Memory，错误回忆、遗漏、检索失败；Reflection，进展误判、结果误解、错误归因；Planning，不可行策略、忽略约束、低效或不连贯子目标；Action，格式错误、参数错误、动作与计划脱节；System-level，工具崩溃、API mismatch、步数上限和环境错误。

AgentErrorBench 包含 200 条代表性失败轨迹：ALFWorld 100、WebShop 50、GAIA 50。10 名有 NLP/LLM agent 经验的研究生 annotator 按 decision-step 标注错误类型，并识别解释下游 cascade 的最小 root-cause failure，而不是标出所有表面错误。标注前有训练和三轮 pilot calibration，部分轨迹 double annotation 后仲裁；跨模块 Cohen's kappa 为 0.55。

AgentDebug 推理流程三阶段：第一，按 step 和模块把错误映射到 taxonomy；第二，检测 critical error，定义为最早使轨迹不可恢复并直接导致最终失败的步骤/模块/错误类型；第三，从该 critical step 开始用针对性反馈 re-rollout，若仍失败则更新反馈，最多固定尝试次数。检测指标包括 Step accuracy、Step+Module accuracy、All Correct（Step+Module+Error Type）。

## 实验与发现

AgentErrorBench 中失败多集中在中段 steps 6-15。模块分布显示 Planning 78、Reflection 39、Memory 38、Action 22、System 22；常见类型包括 inefficient plan 48、over simplification 22、progress misjudge 20、impossible action 16、constraint ignorance 14、hallucination 13。

Critical error detection 上，AgentDebug 平均 Step accuracy 45.0%、Step+Module 31.3%、All Correct 24.3%。最强 baseline Direct Prompting 平均为 28.0%、10.0%、0.3%；Brute Force 和 Binary Search 更低。在 GAIA 上 AgentDebug Step accuracy 58.0%，All Correct 38.0%，明显高于 baseline。

下游恢复中，AgentDebug 在 ALFWorld 三个 backbone 上均提升成功数：GPT-4o-mini 从 21 到 55，Qwen3-8B 从 48 到 74，Qwen3-Next-80B 从 60 到 84。扩展到 GAIA 和 WebShop 后仍优于 Self-Refine 与 Best-of-N，最高相对提升约 26%。Ablation 显示更多 targeted attempts 持续增益，GPT-4.1 作为 detector 明显强于 Llama-3.3-70B、GPT-4o-mini、Qwen3-Next-80B；Modular rollout 成功率 0.38，高于 Memory+ReAct 0.34、Reflection 0.32、ReAct 0.26、Act-only 0.10。

## 局限/适用边界

Benchmark 只有 200 条失败轨迹，且覆盖 ALFWorld、GAIA、WebShop 三类环境，尚未覆盖多模态、生产软件工程、安全关键任务或多 agent 协作。人工 root-cause 标注本身有主观性，kappa 0.55 说明一致性有限。AgentDebug 依赖强 detector LLM，成本和 judge 偏差明显；论文中算法注释与正文对“counterfactual/LLM detection”的表述也需要实现层面进一步澄清。re-rollout 从中间步骤恢复在某些不可逆环境中不一定可行。

## 对 Agent Harness Engineering 的启发

失败轨迹不能只标最终失败原因，应标最早 critical step、模块、错误类型和下游 cascade。Harness 应把 agent loop 拆成 memory/reflection/planning/action/system，记录每步结构化状态和反馈，这样才能做 root-cause regression。调试预算应集中在关键失败点，而不是简单 Best-of-N 重跑。对可复现环境，harness 可以提供 checkpoint/re-rollout 能力；对不可逆环境，则至少要提供 counterfactual evaluator 或 sandbox replay。
