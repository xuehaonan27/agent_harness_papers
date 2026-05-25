# Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena

- 原 PDF 链接：[`papers/V_Verification_Evaluation/246_judging_llm_as_a_judge_with_mt_bench_and_chatbot_arena.pdf`](../../papers/V_Verification_Evaluation/246_judging_llm_as_a_judge_with_mt_bench_and_chatbot_arena.pdf)
- 核心一句话：这篇论文系统验证 GPT-4 作为开放式聊天评测 judge 能与人类偏好达到 80% 以上一致，但同时明确揭示 position、verbosity、self-enhancement 和 reasoning judge 偏差。

## 解决的问题/评测对象

评测对象是 LLM-based chat assistants 的开放式、多轮、偏好对齐能力。传统 MMLU、GSM8K、HumanEval 等封闭 benchmark 无法反映用户对 chat assistant 的偏好，尤其是多轮指令遵循、帮助性、详细度和人类可用性。人工评测昂贵且慢，因此作者研究 LLM-as-a-judge 是否可作为可扩展替代。

## 核心思想

论文提出两个偏好 benchmark：MT-Bench 和 Chatbot Arena，并用人类投票作为 gold/reference，系统检验 LLM judge 与人类是否一致。LLM-as-a-judge 有三种形态：pairwise comparison、single answer grading、reference-guided grading。强 LLM judge 的优点是规模化和可解释，能给出分数之外的文字理由。

## 方法/指标/基准设计精华

MT-Bench 包含 80 个高质量多轮问题，覆盖 writing、roleplay、extraction、reasoning、math、coding、knowledge I/STEM、knowledge II/humanities/social science，每类 10 个。Chatbot Arena 是匿名双模型对战平台，用户同时与两个模型对话并投票，收集真实场景偏好。

MT-Bench 实验中，6 个模型回答 80 题，58 名 expert-level labelers 产生约 3K votes；Chatbot Arena 从 30K votes 中抽样 3K single-turn votes，覆盖 2114 个 unique IP。agreement 定义为两类 judge 在随机题目上的一致概率，可包含或排除 tie。作者还专门测四类 judge 风险：position bias、verbosity bias、self-enhancement bias、math/reasoning grading limitation。

## 实验与发现

GPT-4 与人类高度一致。在 MT-Bench 无 tie 设置下，GPT-4 与 human agreement 达 85%，高于 human-human 的 81%。Chatbot Arena 上也显示类似趋势，GPT-4 更肯定、非 tie votes 更多。GPT-4 single-answer grading 与 pairwise GPT-4 和人类偏好都较一致，说明其内部 rubric 相对稳定，也更可扩展。

偏差分析很关键。Position bias 测试中，GPT-4 默认 prompt 交换顺序后一致率 65.0%，仍有 30.0% 偏向第一个答案；rename prompt 下一致率 66.2%。Claude-v1 默认甚至 75.0% 偏向第一个。Verbosity “repetitive list” attack 中，Claude-v1 和 GPT-3.5 failure rate 都是 91.3%，GPT-4 为 8.7%，较好但不是零。Math judge 默认 prompt 在 20 次比较中失败 14 次，CoT 降到 6 次，reference-guided 降到 3 次。Self-enhancement 上，GPT-4 相比人类对自己答案的 win rate 高约 10%，Claude-v1 高约 25%，但作者认为证据不足以定论。

模型评测上，MT-Bench score 显示 GPT-4 8.99，GPT-3.5 7.94，Vicuna-13B 6.39，LLaMA-13B 2.61；传统 benchmark 与偏好 benchmark 互补，单一指标无法决定模型质量。

## 局限/适用边界

LLM judge 不是客观真值，尤其在数学、推理、安全和细微事实判断中会被候选答案误导。Pairwise comparison 随模型数二次增长，不适合大规模全量比较；single grading 更便宜但可能随 judge 版本改变分数尺度。Arena 用户自选、问题不可控，可能有样本偏差。MT-Bench 只有 80 题，容易过拟合。GPT-4 judge 与人类一致不等于能评估比 GPT-4 更强或不同偏好的模型。

## 对 Agent Harness Engineering 的启发

Agent harness 若使用 LLM judge，至少要实现答案顺序交换、tie 处理、reference-guided prompt、few-shot/bias 校准和 judge 版本锁定。开放式轨迹评测可采用 hybrid：规则 verifier 先判可执行事实，LLM judge 只处理质量、帮助性、解释性等难规则化维度。每个 judge 指标都应有 bias probes 和人类校准集，否则 leaderboard 可能主要反映 judge 偏好而非 agent 真实能力。
