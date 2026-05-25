# A-Mem: Agentic Memory for LLM Agents

- 原 PDF：[`papers/C_Context_Memory/236_a_mem_agentic_memory_for_llm_agents.pdf`](../../papers/C_Context_Memory/236_a_mem_agentic_memory_for_llm_agents.pdf)

## 核心一句话

A-Mem 借鉴 Zettelkasten，把每条交互写成带上下文、关键词、标签、嵌入和链接的原子笔记，并让新记忆触发自动链接与旧记忆演化，从而形成可持续自组织的 agent 记忆网络。

## 解决的问题

传统 agent 记忆多是预定义读写点、固定 schema 或简单向量检索；即使用图数据库，也常依赖预设实体关系，难以在新任务中自发形成新的组织方式。长期 agent 需要的不只是存取历史，还要把新经验融入既有知识结构，更新旧记忆的语义解释。

## 核心思想

A-Mem 把记忆系统本身做成 agentic：LLM 不只参与回答，也参与构建记忆笔记、判断记忆之间的联系、更新历史记忆的上下文描述。每条记忆可以同时属于多个“box”式主题簇，类似 Zettelkasten 中通过链接形成的知识网络。

## 方法/算法精华

每个记忆 `mi = {ci, ti, Ki, Gi, Xi, ei, Li}`：原始内容、时间戳、LLM 生成关键词、标签、上下文描述、嵌入和链接集合。Note construction 阶段用 LLM 从交互内容生成 `Ki/Gi/Xi`，再把内容和属性拼接后编码为向量。

Link generation 阶段，新记忆先用余弦相似度取 top-k 近邻，形成 `Mnear`，再让 LLM 分析候选记忆与新记忆的共同属性，生成链接集合。Memory evolution 阶段不是只更新新记忆，而是逐个对近邻旧记忆 `mj` 调用 LLM，输入新记忆、其它邻居和 `mj` 自身，改写旧记忆的上下文描述、关键词和标签，使历史笔记随新经验重新解释。

检索时，用查询嵌入取 top-k 相关记忆，并可沿链接带出相关记忆。论文默认 top-k 取 10，以控制上下文长度和写入成本；附录提示模板要求 note construction 输出一行式 context、关键词、标签，link generation 输出可解释关联，evolution 输出更新后的 memory 字段，因此 A-Mem 的状态变化可以落成结构化日志而非黑盒向量更新。

## 实验与发现

主要评测 LoCoMo 长期对话 QA 和 DialSim 多方长期对话。LoCoMo 包含 single-hop、multi-hop、temporal、open-domain、adversarial 问题。比较 LoCoMo、ReadAgent、MemoryBank、MemGPT，并在 GPT-4o-mini、GPT-4o、Qwen2.5、Llama 3.2 等模型上测试。指标包括 F1、BLEU-1、ROUGE、METEOR、SBERT similarity 和平均 token 长度。

A-Mem 在多数非 GPT 基座上全面领先，在 GPT 基座上 multi-hop 和 temporal 尤其强。例如 GPT-4o-mini 下，A-Mem multi-hop F1 27.02、temporal F1 45.85、single-hop F1 44.65，平均输入记忆约 2520 tokens；而 LoCoMo/MemGPT 使用约 16900 tokens。DialSim 上 A-Mem F1 3.45，高于 LoCoMo 2.55 和 MemGPT 1.18。消融显示同时移除 link generation 与 memory evolution 后性能大幅下降；只保留 link generation 有中间收益，完整模型最佳。扩展实验显示 100 万记忆规模下检索仍为微秒级，存储线性增长。

k 值实验也说明“更多记忆”不是单调更好：较大的 k 会提供更多上下文，但也增加噪声和 token；论文把 k=10 作为稳定默认值，而不是追求全量历史。百万级实验中，A-Mem 从 1K 到 1M 记忆检索时间约从 0.31 微秒增至 3.70 微秒，主要开销仍在 LLM 写入、链接和演化调用。

## 局限/适用边界

记忆组织质量依赖底层 LLM 生成标签、上下文和演化判断的能力，不同模型可能形成不同结构。多次 LLM 调用增加写入成本和异步复杂度。论文当前集中在文本对话，未覆盖多模态记忆、强一致性事务、隐私擦除或事实冲突审计。实验中的部分绝对分数较低，说明长期对话 QA 本身仍难。

## 对 Agent Harness Engineering 的启发

Harness 的记忆写入不应只存原始消息和 embedding。更有价值的是将每个事件规范化成原子笔记，包含时间、来源、摘要、标签、上下文解释、链接和版本。新记忆进入时应触发“相似检索 -> 链接判断 -> 旧记忆演化”的后台任务，并保留演化日志。对于项目型 agent，A-Mem 的结构适合维护需求、bug、决策、用户偏好和代码事实之间的动态关系。
