# Failure Modes in LLM Systems: A System-Level Taxonomy for Reliable AI Applications

- 原 PDF 链接：[`papers/V_Verification_Evaluation/224_failure_modes_in_llm_systems_a_system_level_taxonomy_for_reliable_ai_applications.pdf`](../../papers/V_Verification_Evaluation/224_failure_modes_in_llm_systems_a_system_level_taxonomy_for_reliable_ai_applications.pdf)
- 核心一句话：这篇论文把 LLM 可靠性从“模型答错”提升到系统工程问题，提出 3 大类 15 种隐藏失败模式，并强调评测必须覆盖稳定性、漂移、复现性、工具集成和成本约束。

## 解决的问题/评测对象

评测对象是生产环境中的 LLM 应用和 AI agent 系统，而非单次 prompt-response。论文指出，POC 阶段的准确率、perplexity、静态 benchmark 分数无法揭示多步工作流、工具调用、版本更新、上下文截断、成本削减和多 agent 协作中的系统级失效。核心问题是：如何在生产生命周期内信任 agent 响应，而不仅是在演示中信任一次回答。

## 核心思想

作者把隐藏失败模式按 pipeline 位置分成三类：Reasoning failures 发生在模型内部推理；Input and context failures 来自 prompt/context 接口脆弱性；System and operational failures 出现在生成之后的工具、业务逻辑、协作和运维层。论文强调这些不是孤立模型错误，而是系统架构中的交互性、不可见性和级联传播问题。

## 方法/指标/基准设计精华

15 种失败模式包括：

1. Reasoning failures：hallucinations/factual inaccuracies、logical inconsistency/self-contradiction、multi-step planning collapse/looping、overconfidence/calibration failure、failure to follow task constraints。
2. Input and context failures：ambiguous or incomplete prompts、prompt injection/adversarial inputs、loss of context/truncation、domain mismatch/out-of-distribution inputs、conflicting or overlapping instructions。
3. System and operational failures：tool/API invocation errors、external tool failure/runtime breakdowns、communication breakdowns in multi-agent workflows、misalignment with application logic/business rules、cost-driven degradation/accuracy trade-offs。

论文还提出评测缺口：静态 benchmark 不测 repeated runs、prompt perturbations、time/version drift；开放式任务缺 ground truth 时依赖人类或 LLM judge，而 judge 可能有顺序偏差和不稳定；缺少 drift、consistency、cross-version stability 的标准指标；缺少可追踪 prompt、retrieval logs、context snapshots、tool-call traces。

## 实验与发现

这是一篇 taxonomy/position-style 论文，不提供新的系统 benchmark 实验。它综合引用既有研究和生产问题，指出多步推理输出可出现 20% 到 30% 以上 divergence，LLM-as-judge pairwise meta-evaluation 中接近一半比较可能随顺序翻转。论文强调真正的生产失败常表现为 silent regression、格式或 tool-call ordering 改变、观测不足、成本优化导致上下文裁剪或降级模型，最终让质量下降先被用户发现，而不是被监控系统发现。

## 局限/适用边界

论文的分类有启发性，但没有随文发布标注数据、检测器或可运行评测协议，部分结论依赖二手文献和工程推断。15 类之间可能重叠，例如约束不遵循、冲突指令和业务规则错配在实际系统中很难完全分开。缺少不同领域的严重度权重和量化发生率。作为综述/框架，它适合作为 checklist，不适合直接当 leaderboard。

## 对 Agent Harness Engineering 的启发

Agent harness 应新增可靠性维度：同一任务多次运行的 variance、prompt paraphrase robustness、context truncation sensitivity、cross-version regression、tool schema adherence、business-rule validator、cost-mode degradation、multi-agent state consistency。生产评测必须保存 versioned prompts、retrieval snapshots、tool traces、model/version/config、成本策略和错误传播链。最终目标不是只提高 accuracy，而是让每类系统级失败都有检测信号、回归测试和治理阈值。
