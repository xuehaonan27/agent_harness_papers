# Token-Budget-Aware LLM Reasoning

- 原 PDF：[`papers/C_Context_Memory/086_token_budget_aware_llm_reasoning.pdf`](../../papers/C_Context_Memory/086_token_budget_aware_llm_reasoning.pdf)

## 核心一句话

TALE 证明 CoT 推理中存在大量可压缩冗余 token，并通过按问题动态估计推理预算或后训练内化预算意识，在小幅准确率损失下显著降低输出 token 和成本。

## 解决的问题

CoT、Tree-of-Thought、反思式推理能提高正确率，但推理输出常常过长，导致延迟、费用和能源成本上升。简单要求“少于 N tokens”并不稳定：预算太小反而会让模型放弃遵守长度约束，输出更长的推理链。论文称此为 token elasticity。

## 核心思想

不同题目需要不同推理长度。与固定压缩或固定短回答不同，TALE 先理解“这道题大概需要多少 reasoning tokens”，再把预算写入 prompt；或者离线搜索最优预算生成训练目标，让模型学会在不显式提示预算时也输出更短推理。

## 方法/算法精华

论文先提出最优预算搜索。右边界设为 vanilla CoT 的实际输出 token 数，在隐式单调性假设下二分搜索；可行性不仅要求答案正确，还要求当前预算下的实际 token 数低于上一次预算。由于过小预算会触发 token elasticity，最终目标不是最小预算，而是同时保持正确且实际 token 最低的合理预算。

TALE 有两种实现。TALE-EP 使用零样本预算估计 prompt，让同一个推理 LLM 先输出预算，再构造“Let’s think step by step and use less than budget tokens”类提示。TALE-PT 则用离线搜索得到的最优预算生成目标答案，再用 SFT 或 DPO 后训练模型：SFT 学习短而正确的目标输出，DPO 将预算内输出作为正样本、vanilla CoT 输出作为负样本。

## 实验与发现

评测覆盖 GSM8K、GSM8K-Zero、MathBench 的 arithmetic/middle/high/college，并在 GPT-4o-mini、GPT-4o、Yi-lightning、o3-mini 和 Llama-3.1-8B-Instruct 上测试。指标是 Accuracy、平均输出 tokens、平均费用。

TALE-EP 在 GPT-4o-mini 上平均准确率 81.03%，vanilla CoT 为 83.75%；输出 token 从 461.25 降到 148.72，减少约 67%，费用约降到 41%。在 MathBench-College 多模型实验中，TALE-EP 平均减少约 64.6% 输出 tokens，并保持接近的准确率。TALE-PT 在 Llama-3.1-8B 上也能把 GSM8K/GSM8K-Zero token 降低约 50%，其中 SFT 版本通常准确率更好，DPO 更强调偏好对齐。

## 局限/适用边界

实验主要是文本数学推理，不覆盖多模态输出、工具调用推理或长上下文检索式任务。TALE-EP 多一次预算估计调用，输入成本未必总是可忽略；TALE-PT 需要离线搜索训练目标。预算过紧可能损伤小模型正确率，尤其是需要长链推理或中间校验的任务。

## 对 Agent Harness Engineering 的启发

Agent Harness 可以把 token 预算作为调度与提示策略的一等公民：为不同任务类型估计“推理 token 上限”，并记录实际输出 token、正确率、重试率。对可判分任务，可离线搜索预算来生成短推理示例；对线上 agent，可在 planner、retriever、answerer 阶段分别设置预算，而不是全链路默认 verbose CoT。关键指标应是“单位正确答案成本”，而不只是模型准确率。
