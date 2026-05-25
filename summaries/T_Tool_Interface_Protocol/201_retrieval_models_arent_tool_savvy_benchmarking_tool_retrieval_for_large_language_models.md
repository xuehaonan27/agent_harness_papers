# Retrieval Models Aren't Tool-Savvy: Benchmarking Tool Retrieval for Large Language Models

## 原 PDF 链接
https://arxiv.org/pdf/2503.01763

## 核心一句话
ToolRet 证明工具检索不是普通文档检索的简单变体：即使强 IR 模型在 43K 工具池上也召回不足，低质量检索会直接拉低 tool-use agent 的任务通过率。

## 解决的问题/问题模型
大规模工具系统不能把所有工具塞进上下文，必须先从工具库中检索候选工具。以往 ToolBench 等 benchmark 通常为每个任务人工预选 10-20 个工具，绕开了真实部署中的上游检索难题。论文把工具检索建模为：输入用户 query 和可选 instruction，从 43K 工具文档中检索一个或多个目标工具。

## 核心思想
构建独立的、异构的工具检索 benchmark，并把检索指标与下游 agent pass rate 关联起来。工具检索需要理解“任务意图 -> 工具功能”的精细匹配，低词面重叠、多目标标签和工具功能重叠使普通 IR 训练目标不足。

## 方法/系统/算法精华
- ToolRet 汇集 34 个公开 tool-use 数据集，统一成 IR 格式，包含 query、instruction、target tools 和工具文档。
- 评测集包含 7,615 个检索任务和 43,215 个工具；其中 Web API 4,916 题/36,978 工具，Code Function 950 题/3,794 工具，Customized App 1,749 题/2,443 工具。
- 平均 query/instruction 长度为 46.87/43.43 tokens，平均工具文档长度 174.56 tokens；每个 query 平均目标工具 2.17 个。
- Query 与目标工具 ROUGE-L 只有 0.06，显著低于 NQ/MS MARCO 的 0.31/0.34，显示词面匹配极弱。
- 指标包括 NDCG@K、Recall@K、Precision@K 和 Completeness@K；Completeness@K 要求所有目标工具都在 top-K 中。
- ToolRet-train 扩展 ToolACE、ToolBench、APIGen 训练集，得到 205,826 个训练实例，每题平均目标工具 2.31，并用 hard negatives 做对比训练。

## 实验与发现
- 在不加 instruction 的设置中，所有 retriever Completeness@10 都低于 35%，Recall@10 低于 52%，说明真实工具检索远未解决。
- 加入 instruction 后整体提升明显。表 5 中，bge-reranker-v2-gemma 平均 NDCG@10/C@10 为 47.52/48.90，jina-reranker-v2-base 为 47.17/47.86，gte-Qwen2-1.5B-inst 为 45.96/45.39。
- 常规 reranker 未必有效：MonoT5 重排 NV-Embed-v1 的结果会让平均 NDCG@10 从 33.83 降到 28.92，说明普通 relevance reranking 不等于工具适配。
- ToolBench 端到端实验显示检索会直接影响 agent：GPT-3.5 oracle pass rate 在 G1/G2/G3 为 62.00/57.20/67.40；换成 bge-large 检索后降到 50.60/49.00/56.90。
- 经过 ToolRet-train 训练后，bge-large 在 GPT-3.5 上 G1/G2/G3 pass rate 提升到 59.50/58.40/59.20；ToolLLaMA 上也有 5%-26% 不等的提升。
- 论文总结训练后的 IR 模型能让 tool-use LLM pass rate 提升 10%-20%，调检索器可能比重新训练 LLM 更便宜。

## 局限/适用边界
当前 benchmark 仅覆盖英文文本检索，不含多模态工具。评测假设“先检索一次再调用”，未覆盖执行中动态追加检索。异构数据集合并带来 one-to-many 问题：某些未标注工具也可能能解决任务。prompt/instruction phrasing 敏感性仍未充分研究。

## 对 Agent Harness Engineering 的启发
工具检索必须作为一等组件单独评测，不能只看模型拿到 oracle 工具后的调用成功率。Harness 应记录 query、instruction、候选工具、目标工具、下游 pass rate 的关联，并允许多个功能等价工具。检索输入应包含明确任务指令，工具检索器需要工具域训练数据和 hard negative，而不是直接复用通用 embedding。
