# Evaluating Memory in LLM Agents via Incremental Multi-Turn Interactions

## 原 PDF 链接

https://arxiv.org/pdf/2507.05257

## 核心一句话

MemoryAgentBench 用增量多轮输入评测四种记忆能力：准确检索、测试时学习、长程理解和选择性遗忘；结果显示现有方法各有所长但都没有完整记忆能力。

## 解决的问题/评测对象

论文评测 memory agents，即带上下文缓存、RAG、结构化外部记忆或 agentic memory loop 的 LLM agent。它针对传统长上下文 benchmark 一次性喂全文、不能模拟信息逐步到来的问题。

## 核心思想

记忆不是无限上下文，而是对历史的压缩、筛选、更新和再推理。评测时应把文本切成按时间顺序到来的多轮 user-assistant chunk，要求 agent 逐步吸收，再在同一上下文后回答多个问题，从而触发真实 memory write/retrieve/update 路径。

## 方法/指标/基准设计精华

- 四类能力：Accurate Retrieval（AR）、Test-Time Learning（TTL）、Long-Range Understanding（LRU）、Selective Forgetting（SF）。
- AR 数据：SH/MH Doc QA、LongMemEval(S*)（5 段长对话约 355K tokens、300 问）、新构建 EventQA。
- TTL 数据：BANKING77、CLINC150、NLU、TREC Coarse/Fine，以及基于电影对话历史的推荐任务。
- LRU 数据：∞Bench-Sum 小说摘要、Detective QA 长程推理。
- SF 数据：FactConsolidation-SH/MH，基于 MQUAKE 的真实事实和后续反事实更新，构造 6K、32K、64K、262K 长上下文，要求以最新事实为准。
- 指标：准确率、Recall@5、F1/LLM-as-judge 摘要评分等；所有 agent 使用标准化 prompt 和交互协议。

## 实验与发现

比较长上下文 agent（GPT-4o、GPT-4o-mini、GPT-4.1-mini、Gemini-2.0-Flash、Claude-3.7-Sonnet）、简单/embedding/结构化 RAG（BM25、Contriever、OpenAI embeddings、Qwen embedding、RAPTOR、GraphRAG、MemoRAG、HippoRAG-v2、Mem0、Cognee、Zep）和 agentic memory（Self-RAG、MemGPT、MIRIX）。主要结论：RAG 在 AR 上通常优于 GPT-4o-mini backbone；长上下文模型在 TTL 和 LRU 上最好，因为它们能整体利用长历史，而 RAG 只取局部片段；所有方法在 SF，尤其 multi-hop selective forgetting 上失败，最高约 7% accuracy。总体分数中 Claude-3.7-Sonnet 约 49.6、GPT-4o 约 48.8、GPT-4o-mini 约 42.2，HippoRAG-v2 约 41.6，MIRIX(4.1-mini) 约 37.7。TTL 的零样本基线平均低于 4%，而给全历史的 GPT-4o-mini 约 48.6%，说明任务确实在测测试时学习。

## 局限/适用边界

增量 prompt 会影响不同系统的 memory trigger；部分 LRU 评分依赖 LLM judge；FactConsolidation 是受控合成任务，真实世界遗忘决策更模糊。RAG 的 chunk size、TopK、索引成本和 API 模型版本会影响结果，复现需固定这些设置。 benchmark 主要测文本记忆，没有完整工具行动闭环。

## 对 Agent Harness Engineering 的启发

记忆 harness 应按能力矩阵拆测：检索、学习、全局理解、覆盖/遗忘。评测要模拟信息按时间到达，而不是一次性塞全文；同一长历史应配多个查询以摊薄构建成本。必须加入冲突事实和“以后者为准”的 overwrite 测试，并报告 chunk size、TopK、索引/推理成本和 judge 配置。
