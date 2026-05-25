# Lost in the Middle: How Language Models Use Long Contexts

- 原 PDF：[`papers/C_Context_Memory/133_lost_in_the_middle_how_language_models_use_long_contexts.pdf`](../../papers/C_Context_Memory/133_lost_in_the_middle_how_language_models_use_long_contexts.pdf)

## 核心一句话

长上下文模型并不会均匀使用上下文：相关信息放在开头或结尾时表现最好，放在中间时显著下降，形成典型 U 型位置偏差。

## 解决的问题

很多 RAG 和 agent 系统假设“只要上下文窗口足够长，把更多材料塞进去就更好”。这篇论文系统检验模型是否真的能在长输入中稳定访问相关信息，尤其是当答案证据位于不同位置时，性能是否保持不变。

## 核心思想

如果模型能鲁棒使用长上下文，那么只改变相关文档的位置，不应改变答案准确率。论文通过两个受控任务测试这一点：多文档问答和合成 key-value 检索。两者都固定答案内容，只改变上下文长度和相关信息位置。

## 方法/算法精华

多文档 QA 使用 NaturalQuestions-Open：每个问题构造 k 个文档，其中一个包含答案，其余是由 Contriever 检索但不含答案的干扰文档。通过重排文档，把答案文档放在开头、中间或末尾。指标是答案字符串是否出现在模型输出中。

key-value 检索任务使用 JSON 格式 UUID 键值对，模型给定一个 key，返回对应 value。该任务几乎不需要语义推理，主要测试从上下文精确取回 token 的能力。论文还比较 decoder-only 与 encoder-decoder、query-aware contextualization、instruction tuning 的影响，并做了开放域 QA 的 retriever-reader 案例研究。

## 实验与发现

模型包括 GPT-3.5-Turbo、GPT-3.5-Turbo-16K、Claude-1.3、Claude-1.3-100K、MPT-30B-Instruct、LongChat-13B-16K 等。多文档 QA 中，性能随答案位置呈 U 型：开头和结尾最好，中间最差。GPT-3.5-Turbo 在 20/30 文档设置中，中间位置性能可比 closed-book 还低。扩展上下文版本并不一定比普通版本更会用上下文；当输入都能放进窗口时，两者曲线几乎重合。

key-value 任务中，Claude 表现接近完美，但 GPT-3.5、MPT 等仍在中间位置下降。query-aware contextualization 对 key-value 帮助很大，但对多文档 QA 改善有限。开放域 QA 中，retriever recall 随 top-k 增长继续提高，而 reader accuracy 很早饱和；从 20 到 50 个文档只带来约 1%-1.5% 提升，却显著增加成本和延迟。

## 局限/适用边界

论文模型和 API 是 2023 年前后的代表，绝对数值会随新模型变化；但“位置敏感性”作为评估维度仍然重要。多文档 QA 依赖检索器和 NaturalQuestions 构造，可能与企业私有知识库不同。key-value 是合成任务，能隔离检索能力，但不能完全代表真实语义推理。

## 对 Agent Harness Engineering 的启发

不要把长上下文当作可靠记忆系统。Harness 应显式测试证据位置敏感性，至少评估证据在开头、中间、结尾时的性能差异。RAG 结果需要重排与截断策略：最可信、最相关、最需要引用的证据应放在提示前部或靠近问题处。对长任务，结构化记忆、摘要、分页检索和迭代查询往往比一次性塞入更多上下文更稳。
