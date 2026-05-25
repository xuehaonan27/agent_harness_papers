# A Survey on LLM-as-a-Judge

## 原 PDF 链接

https://arxiv.org/pdf/2411.15594

## 核心一句话

LLM-as-a-Judge 的核心问题不是“能不能自动打分”，而是如何通过 prompt、模型选择、后处理、偏差缓解和 meta-evaluation 构造可靠 judge。

## 解决的问题/评测对象

论文综述 LLM 作为评审者的定义、管线、应用场景和可靠性评估方法。评测对象既包括被 judge 的模型/数据/agent/推理过程，也包括 judge 系统本身的可靠性。

## 核心思想

作者将基础形式写成 `E <- P_LLM(x ⊕ C)`：judge LLM 基于输入和上下文生成评分、选择、标签或解释。进一步引入可靠性形式 `R <- f_R(P_LLM, x, C)`，强调一致性、鲁棒性和人类对齐需要额外校准、验证和标准化。

## 方法/指标/基准设计精华

- 基本输入/输出：输入为待评对象 `x`（模型回答、数据样本、agent 轨迹或推理过程）、评价上下文 `C`（rubric、参考答案、任务说明、候选顺序等）和 judge prompt；输出可为数值分数、二元标签、pairwise 胜负/平局、多选结果或解释文本。
- ICL 评审形式：生成分数、Yes/No 判断、pairwise comparison、multiple-choice selection。Pairwise 往往比绝对打分更稳定、更贴近人类偏好，并可扩展为 two-option、three-option tie、four-option tie 等模式。
- 模型选择：通用强模型（如 GPT-4）稳定但黑盒、版本依赖和隐私风险大；fine-tuned judge 成本低但容易过拟合自建测试集、泛化弱。
- 后处理：规则抽 token、logit normalization、句子/段落选择、score aggregation；都可能因格式变化、tokenization 或风格偏差导致静默错误，因此需要保留原始 judge response。
- 可靠性增强：few-shot、高质量 rubrics、评价步骤/标准分解、结构化输出、候选顺序打乱、pairwise 替代 scoring、专门 fine-tuning、反馈驱动迭代、多 judge/多轮集成、score smoothing、自验证。
- Meta-eval 维度：与人类判断一致性、偏差、对抗鲁棒性。指标包括 percentage agreement、Cohen's Kappa、Spearman correlation、precision/recall、position consistency、preference fairness、conflict rate。

## 实验与发现

论文汇总 MT-Bench、Chatbot Arena、FairEval、PandaLM、EvalBiasBench、CALM、JudgeBench、MLLM-as-a-Judge 等 benchmark，并把 judge 应用分为评模型、评数据、评 agent 和评推理过程。典型偏差包括 position bias、length/verbosity bias、style bias、concreteness/citation bias、self-enhancement bias、cultural/diversity bias。位置交换、匿名化、pairwise 替代评分、criteria/step decomposition、多 judge 集成和冲突检测能缓解部分偏差，但不能解决所有问题。对抗研究显示，插入无关但诱导性的短语、epistemic markers、无意义系统提示或 benchmark artifact，可能显著操纵 judge 输出。

## 局限/适用边界

这是综述，且 LLM judge 生态变化很快；许多 benchmark 主要关注模型回答评价，对数据标注、agent 轨迹和长时一致性的 meta-evaluation 不足。LLM judge 仍继承训练数据偏差、版本漂移、prompt 敏感和对抗脆弱性，高风险场景不能直接替代专家。

## 对 Agent Harness Engineering 的启发

Agent 评测若使用 LLM judge，必须把 judge 当成被测组件：固定版本和 prompt，使用结构化输出，记录原始 judge 响应，做候选顺序交换、匿名化、多 judge 或多轮一致性检查，并放入人类标注校准集和对抗样本。对 agent 轨迹评价尤其要避免只看“答案好不好”，还要判定是否越权、是否投机、是否违反工具和环境约束。
