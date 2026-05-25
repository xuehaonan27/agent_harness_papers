# FrugalGPT: How to Use Large Language Models While Reducing Cost and Improving Performance

**原 PDF 链接**：[051_frugalgpt_how_to_use_large_language_models_while_reducing_cost_and_improving_performance.pdf](../../papers/O_Observability_Operations/051_frugalgpt_how_to_use_large_language_models_while_reducing_cost_and_improving_performance.pdf)

## 核心一句话

FrugalGPT 通过模型级联和预算感知路由，让简单样本走便宜模型，困难样本再升级到强模型，从而在成本、延迟和质量之间做系统性折中。

## 解决的问题

不同 LLM 的价格、延迟和任务能力差异巨大，最强模型并不总是必要。固定使用 GPT-4 会浪费成本，固定使用小模型又会损失质量；人工规则路由难以覆盖任务分布变化。

## 核心思想

论文提出三类节省策略：prompt adaptation、LLM approximation 和 LLM cascade。核心实现是级联：按由便宜到昂贵的顺序调用模型，用生成结果评分器判断当前答案是否足够好；若置信度不足，再调用下一层模型。

## 方法/系统/算法精华

FrugalGPT 把路由看成预算约束下的优化问题。输入是查询、可用 LLM API 集合、每个 API 的输入 token/输出 token/固定请求成本、预算和验证集；输出是一条级联策略，包括模型顺序和每层停止阈值。训练阶段先在验证集上调用候选模型，用轻量 scorer（论文案例用 DistilBERT 回归器）学习 `g(query, answer)` 可靠性分数，再搜索长度为 3 的级联和阈值，使平均成本不超过预算且任务得分最大。推理时，输入先进入便宜模型，评分器根据答案质量估计决定是否停止；若低于阈值才升级到下一模型。该方法不仅选择模型，也选择什么时候停止继续调用。

## 实验与发现

论文在 HEADLINES、OVERRULING、COQA 三类任务和 12 个 LLM API 上实验，结论是模型没有绝对支配关系：便宜模型在部分输入上足够好甚至更好。HEADLINES 案例中预算设为 GPT-4 成本的五分之一，学到的策略是 GPT-J -> J1-L -> GPT-4：GPT-J 分数高于 0.96 直接返回，否则调用 J1-L；J1-L 分数高于 0.37 返回，否则再调用 GPT-4。该策略成本从 33.1 降到 6.5，准确率从 0.857 升到 0.872。整体上 FrugalGPT 可在接近最佳单模型表现的同时最多降低约 98% 成本，也能在相同成本下相对 GPT-4 提升最多约 4% 准确率。

## 局限/适用边界

级联天然增加最坏情况延迟，因为困难样本要顺序调用多个模型；若 API 支持并行调用，级联的成本优势和延迟优势之间还要重新权衡。评分器若校准不好，会过早停止或过度升级。该方法依赖离线验证分布，任务、模型版本、prompt、价格和输入长度变化后需要重新估计。论文的实验集中在分类/阅读理解等可评分任务，开放式 agent 轨迹的“答案足够好”更难定义。

## 对 Agent Harness Engineering 的启发

Harness 应把“调用哪个模型”作为一等策略层，而不是硬编码在 agent 中。实际系统可按任务类型、风险等级、预算、延迟 SLA 和历史成功率做动态级联；同时要把评分器、路由决策、升级原因写入 trace，便于审计成本与质量的因果关系。
