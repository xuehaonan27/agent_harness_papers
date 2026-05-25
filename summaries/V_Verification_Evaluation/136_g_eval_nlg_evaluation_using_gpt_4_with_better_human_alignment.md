# G-Eval: NLG Evaluation using GPT-4 with Better Human Alignment

- 原 PDF 链接：[`papers/V_Verification_Evaluation/136_g_eval_nlg_evaluation_using_gpt_4_with_better_human_alignment.pdf`](../../papers/V_Verification_Evaluation/136_g_eval_nlg_evaluation_using_gpt_4_with_better_human_alignment.pdf)
- 核心一句话：G-Eval 用 GPT-4、自动 CoT 评估步骤、表单式打分和概率加权，把 LLM-as-judge 从直接打分提升为更贴近人类偏好的 NLG 自动评价框架，同时也暴露了 judge 偏爱 LLM 文本的风险。

## 解决的问题/评测对象

论文评测对象是开放式自然语言生成结果，包括摘要和对话回复。BLEU、ROUGE 等参考答案匹配指标对开放式、高多样性生成与人类判断相关性低；中等规模神经 evaluator 需要训练数据；早期 LLM evaluator 又常直接用生成概率或直接输出离散分数，稳定性和人类一致性不足。

## 核心思想

G-Eval 把评价任务本身写成 prompt：给出任务介绍和评价标准，让 LLM 先自动生成详细 Evaluation Steps，再把原文、候选输出和步骤一起输入模型，用表单格式输出分数。离散 1 到 5 分不直接作为最终分，而是用各分数 token 的概率做期望，得到连续分数，减少同分 ties。

## 方法/指标/基准设计精华

框架包括三部分：评价 prompt、auto-CoT 评估步骤、scoring function。对 GPT-3.5 使用 temperature=0；由于当时 GPT-4 API 不提供 token probability，作者用 `n=20, temperature=1, top_p=1` 采样估计分数概率。最终分数为 `sum p(score_i) * score_i`。

Meta-evaluation 使用 SummEval、Topical-Chat、QAGS。SummEval 看摘要 coherence、consistency、fluency、relevance，并用 summary-level Spearman/Kendall 相关；Topical-Chat 看 naturalness、coherence、engagingness、groundedness；QAGS 评估摘要事实一致性。论文同时比较 ROUGE、BERTScore、MoverScore、BARTScore、UniEval、GPTScore 等 baseline。

## 实验与发现

在 SummEval 上，G-Eval-4 平均 Spearman 0.514，高于 UniEval 0.474 和 GPTScore 0.417；去掉 CoT 后降到 0.500，说明评估步骤有帮助。在 Topical-Chat 上，G-Eval-4 平均 Spearman 0.588，G-Eval-3.5 为 0.585，明显高于 UniEval 0.417。在 QAGS 上，G-Eval-4 平均 Pearson/Spearman/Kendall 为 0.599/0.611/0.525，超过 UniEval 的 0.571/0.575/0.465。

概率加权对 Kendall-Tau 可能看起来更差，因为直接离散打分制造大量 ties，会虚高 Kendall；但概率加权提升了区分度，更适合排序类评价。模型能力很关键：G-Eval-3.5 在摘要事实一致性上明显弱于 GPT-4。

最重要的偏差发现是，G-Eval-4 对 GPT-3.5 生成摘要普遍给分更高，即便人类更偏好人工摘要。原数据中人类对人工摘要和 GPT-3.5 摘要的判断一致性也很低，Krippendorff's alpha 仅 0.07，但论文仍提醒：如果把 LLM judge 分数当作训练 reward，可能导致模型自我强化并过拟合 judge 偏好。

## 局限/适用边界

G-Eval 依赖强模型，judge 模型换代会改变分数尺度。GPT-4 概率估计用采样近似，成本高且有随机性。CoT 和评价标准 prompt 对结果敏感。实验集中在英文摘要和对话生成，不能直接推广到 agent 轨迹、工具调用或安全策略裁决。LLM 偏好 LLM 风格文本的问题没有被根除，只是被显式指出。

## 对 Agent Harness Engineering 的启发

Agent harness 中的 LLM-as-judge 应显式拆成评价标准、评价步骤、结构化输出和分数聚合，而不是让 judge 自由评论。连续分数或概率期望能降低 ties，但必须记录采样参数和 judge 版本。更关键的是，harness 要建立 bias probes：交换候选来源、比较人类/模型输出、检查 judge 是否偏爱特定模型风格。LLM judge 适合补充难以规则化的质量指标，但不能替代可执行 verifier 和状态检查。
