# Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory

- 原 PDF：[`papers/C_Context_Memory/057_mem0_building_production_ready_ai_agents_with_scalable_long_term_memory.pdf`](../../papers/C_Context_Memory/057_mem0_building_production_ready_ai_agents_with_scalable_long_term_memory.pdf)

## 核心一句话

Mem0 将长期对话历史压缩成可增量维护、可检索的显式记忆，并用自然语言事实记忆与图记忆两种结构，在 LOCOMO 长期会话问答中取得接近全上下文、但低得多延迟和 token 成本的效果。

## 解决的问题

长上下文窗口只能推迟遗忘，不能解决跨天、跨主题、多会话交互中的持久记忆问题；全量塞入上下文还会带来高延迟、高成本和“中间信息被忽略”的风险。生产级 agent 需要选择性保存重要事实、处理事实更新/冲突，并在回答时只取相关记忆。

## 核心思想

Mem0 的基本版将新一轮用户/助手消息转化为“候选记忆”，再与已有相似记忆比较，执行新增、更新、删除或忽略。增强版 Mem0g 把记忆表示为有向标注图：实体是节点，关系是边，同时保留嵌入和时间元数据，以支持关系与时间推理。

## 方法/算法精华

基础 Mem0 有 extraction 和 update 两阶段。抽取时，LLM 接收异步生成的全局会话摘要、最近 m 条消息和当前消息对，输出显著事实集合。更新时，每个候选事实先用向量检索 top-s 相似记忆，再由 GPT-4o-mini 通过 function calling 选择 `ADD`、`UPDATE`、`DELETE`、`NOOP`，从而保持知识库一致性。实验中 m=10、s=10。

Mem0g 先抽实体及类型，再抽关系三元组；写入 Neo4j 时用实体嵌入做相似节点匹配，并通过 LLM 冲突解析器将过时关系标为无效而非物理删除。检索采用双路径：实体中心检索先定位查询实体并展开邻接子图，语义三元组检索则把查询与关系文本编码后做相似度排序。

## 实验与发现

评测使用 LOCOMO：10 段长对话，平均约 600 轮、26000 tokens，问题分为 single-hop、multi-hop、temporal、open-domain。指标包括 F1、BLEU-1、LLM-as-a-Judge，以及搜索/总延迟和检索 token 数。

Mem0 在 single-hop、multi-hop 上最强，整体 Judge 约 66.88%；Mem0g 在 temporal 和 open-domain 更有优势，整体 Judge 约 68.44%。全上下文 Judge 约 72.90%，但 p95 总延迟约 17.1 秒；Mem0 p95 约 1.44 秒，Mem0g 约 2.59 秒。相对全上下文，Mem0 降低约 91% 以上 p95 延迟，并显著节省 token。相较 RAG，最佳 RAG Judge 约 61%，说明“先抽取为记忆”比“检索原始 chunk”更能减少噪声。

## 局限/适用边界

Mem0g 并非所有场景都优于自然语言记忆；multi-hop 中图结构反而可能引入检索或路径选择开销。方法依赖 LLM 抽取、冲突判断和函数调用质量，低质量模型或强领域术语下可能产生错误记忆。论文评测集中在对话记忆，尚未充分覆盖工具执行、代码任务、多模态或严格合规场景。

## 对 Agent Harness Engineering 的启发

Agent Harness 不应只实现“历史消息窗口 + RAG chunk”。更可靠的结构是事件进入时先做显著事实抽取，再用相似记忆和冲突规则做幂等更新，并保留操作审计。自然语言事实记忆适合低延迟和简单问答；图记忆适合用户关系、时间线、项目依赖和实体状态。评估也要同时看回答质量、检索 token、search latency、total latency，而不是只看语义相似度。
