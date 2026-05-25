# Towards Optimizing the Costs of LLM Usage

**原 PDF 链接**：[198_towards_optimizing_the_costs_of_llm_usage.pdf](../../papers/O_Observability_Operations/198_towards_optimizing_the_costs_of_llm_usage.pdf)

## 核心一句话

QC-Opt 通过预测模型输出质量、预算约束路由和 token 优化，在不实际调用所有模型的情况下优化 LLM 使用成本。

## 解决的问题

企业文档处理任务中，不同 LLM 的价格、tokenizer、延迟和质量差异明显，且没有稳定能力层级。级联方法要先调用模型再判断质量，会增加成本和延迟；随机把请求分给便宜模型又会损害用户体验。

## 核心思想

系统先预测每个候选模型在给定输入上的输出质量，再解一个成本、质量、延迟约束下的模型选择问题；随后用 token-aware 的文本简化和启发式压缩进一步减少输入 token。

## 方法/系统/算法精华

QC-Opt 的输入是一篇文档切分后的多个 section、候选模型集合、每个模型的输入/输出 token 单价、固定调用成本、延迟估计、预算 B、延迟阈值 L 和质量预测器；输出是每个 section 应路由到哪个模型，以及压缩后的输入文本。Smart Router 先用 BERTScore predictor 估计每个模型对每个 section 的摘要质量，并估计输出长度，再在预算 B 和延迟 L 约束下最大化预期质量。论文证明 Budget-Opt 和 Cost-Min 都是 NP-hard，给出 LP relaxation 加 rounding；在无延迟约束的特殊情况下，给定质量阈值的 Cost-Min 可用贪心求最优。Token Optimization 部分包含 BART-large 可控句子简化（用目标 BERTScore 和 token ratio tag 控制压缩）和 tokenizer-aware 规则/启发式选择，目标是在限定质量损失下减少 token 数。

## 实验与发现

在公开和企业数据集上，方法比单模型和随机分配更优。Dataset I 中相对只用 Text-Davinci-003 成本降低约 84.5%，性能提升约 3.2%；Dataset II 中在约 891 成本下达到与 Davinci 类似性能，成本降低约 90%，相对只用 Curie 性能提升约 7.21%。与 FrugalGPT 风格级联相比，QC-Opt 在相同 BERTScore 下成本更低，并避免顺序级联延迟。

## 局限/适用边界

质量预测器本身需要标注或伪标注数据，且以 BERTScore 为代理并不总等同于人工偏好、事实正确性或任务成功。成本模型依赖 API 价格、tokenizer、输出长度和延迟估计，供应商更新后需要重标定。方法主要围绕摘要/文档处理验证，迁移到开放式 agent 任务需要新的质量标签、风险约束、工具调用成本模型和输出长度估计。

## 对 Agent Harness Engineering 的启发

Agent harness 可以把模型选择从“在线试错”改为“预测加优化”。对批量子任务、文档分片、RAG 摘要和低风险工具调用，可以预估质量后直接路由，避免级联多次调用。成本模型应同时包含输入 token、输出 token、固定调用成本和延迟，并随着价格和模型版本更新。
