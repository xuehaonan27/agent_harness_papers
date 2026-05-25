# Ragas: Automated Evaluation of Retrieval Augmented Generation

## 原 PDF 链接

https://arxiv.org/pdf/2309.15217

## 核心一句话

Ragas 将 RAG 评测拆成 faithfulness、answer relevance、context relevance 三个 reference-free 维度，用 LLM 和 embedding 近似替代人工标注。

## 解决的问题/评测对象

论文面向没有标准答案或人工标注的 RAG pipeline 评测，关注检索上下文是否有用、生成答案是否忠实于上下文、答案是否真正回应问题。

## 核心思想

RAG 系统的错误可能来自 retriever，也可能来自 generator。只看最终 QA 准确率或困惑度无法定位问题，因此 Ragas 用三组自动指标分别度量“上下文是否够聚焦”“答案是否被上下文支持”“答案是否对题”。

## 方法/指标/基准设计精华

- 输入/输出：输入为用户问题 `q`、RAG 检索到的 context `c(q)` 和生成答案 `a_s(q)`，不需要 gold answer；输出为三个 0-1 分数和中间 judge 结果。
- Faithfulness：先让 LLM 把答案拆成多个 statement，再逐条判断 statement 是否可由 context 推出；得分为被支持 statement 数 / statement 总数，直接定位 generator hallucination。
- Answer Relevance：根据答案反向生成若干可能问题，用 embedding 计算这些问题与原问题的 cosine similarity，取平均；不评估事实性，只评估是否答题、是否冗余或不完整。
- Context Relevance：让 LLM 从 context 中抽取回答问题必需的句子；相关句占比用于衡量检索上下文是否聚焦，定位 retriever 是否塞入过多无关文本。
- 实现中使用 gpt-3.5-turbo-16k 和 text-embedding-ada-002，并集成 LangChain/LlamaIndex。

## 实验与发现

作者构建 WikiEval：选取 50 个 2022 年之后发生且近期编辑的 Wikipedia 页面，生成问题、答案和候选上下文，并由两名英文流利标注者做 pairwise preference 比较。标注者在 faithfulness/context relevance 上约 95% 一致，在 answer relevance 上约 90% 一致。与人工偏好的一致率：Ragas 在 faithfulness、answer relevance、context relevance 上分别为 0.95、0.78、0.70；GPT Score 为 0.72、0.52、0.63；GPT Ranking 为 0.54、0.40、0.52。context relevance 最难，尤其长上下文中 LLM 难以稳定抽取关键句。

## 局限/适用边界

Ragas 是 reference-free proxy，不等于真实任务正确性。指标依赖 judge LLM、prompt、embedding 模型和 API 版本；WikiEval 规模较小且以 Wikipedia 近期事件为主。Context relevance 对长上下文、句子切分和“必要信息”定义敏感。

## 对 Agent Harness Engineering 的启发

RAG/agent harness 应把评测拆成检索、引用支持、回答相关性，而不是只看最终 pass/fail。所有 judge prompt、模型版本、抽取结果和中间 statement 都应落日志，便于人工抽样校准；Ragas 类指标适合做 CI smoke test，但高风险场景仍需人工/任务级验证。
