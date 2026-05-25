# MemoryBank: Enhancing Large Language Models with Long-Term Memory

- 原 PDF：[`papers/C_Context_Memory/249_memorybank_enhancing_large_language_models_with_long_term_memory.pdf`](../../papers/C_Context_Memory/249_memorybank_enhancing_large_language_models_with_long_term_memory.pdf)

## 核心一句话

MemoryBank 为 LLM 增加长期记忆仓库、相似检索、事件/人格摘要和类 Ebbinghaus 遗忘更新，使聊天机器人能跨多天回忆用户经历并形成用户画像。

## 解决的问题

普通 LLM 缺少持久长期记忆，在 AI companion、心理陪伴、秘书助手等持续交互场景中无法记住过去对话、用户偏好和情绪状态。仅保存完整日志会冗长且不自然，系统还需要选择性遗忘和强化常被回忆的重要记忆。

## 核心思想

MemoryBank 把用户长期交互组织成多层记忆：原始多轮对话、每日事件摘要、全局事件摘要、每日人格洞察和全局用户画像。实时聊天时，当前上下文作为查询检索相关记忆，再与用户画像和事件摘要一起组成 memory-augmented prompt。

## 方法/算法精华

Memory storage 记录带时间戳的完整对话，并用 LLM 将每日对话总结为 daily event，再汇总成 global event。人格理解同样分层：每日根据对话总结用户性格和情绪，再聚合为全局 personality summary。

Memory retrieval 类似知识检索。每个对话轮次和事件摘要都是 memory piece，经双塔 dense retrieval encoder 编码，并用 FAISS 建索引；当前上下文编码为 query，检索最相关记忆。

推理时 prompt 由四块拼接：当前对话、检索出的 relevant memory、global user portrait、global event summary。也就是说，MemoryBank 同时给模型短期上下文、局部事实证据和长期人格/事件摘要；检索准确率只衡量 relevant memory 是否取回，最终 correctness 还取决于模型是否正确使用这些摘要。

Memory updating 借鉴 Ebbinghaus forgetting curve：记忆保持率 `R = exp(-t/S)`，其中 t 是距上次学习或回忆的时间，S 是记忆强度。新记忆初始 S=1；当某条记忆被回忆时，S 加 1 且 t 重置为 0，使其更难被遗忘；低保持率记忆可被概率性遗忘。作者也明确说明这是高度简化的人类记忆模型，没有建模过度学习、意义性差异等更复杂因素。

## 实验与发现

作者构建 SiliconFriend，集成 ChatGPT、ChatGLM、BELLE，其中开源模型用 38K 心理对话做 LoRA 参数高效微调，以增强情感支持。定性实验展示 SiliconFriend 相比基线 ChatGLM 更能给出共情回应、回忆过去推荐的书和算法，并根据不同用户画像推荐活动。

量化实验构造 15 个虚拟用户、10 天中英对话记忆，并人工编写 194 个 probing questions。指标包括 memory retrieval accuracy、response correctness、contextual coherence、model ranking。英文中 SiliconFriend-ChatGPT correctness 0.716、coherence 0.912、ranking 0.818；ChatGLM/BELLE 检索准确率也约 0.81，说明 MemoryBank 可迁移到开源和闭源模型，但最终回答质量仍受基座模型影响。中文中 BELLE 检索准确率 0.856，ChatGPT correctness 0.655、ranking 0.758。

## 局限/适用边界

遗忘模型简化，未处理记忆冲突、错误记忆纠正、隐私删除和多用户边界。评估依赖模拟用户和人工 probing questions，规模有限；检索准确不等于回答正确，开源模型在 coherence 和 correctness 上明显受限。MemoryBank 更适合陪伴式用户记忆，对复杂 multi-hop、结构化实体关系和严格时间推理支持不足。

## 对 Agent Harness Engineering 的启发

Harness 可采用分层用户记忆：原始事件日志用于审计，日/会话摘要用于压缩，用户画像用于个性化，检索记忆用于即时上下文。记忆应有时间戳、强度、最近回忆时间和重要性字段，支持强化、衰减和可解释删除。对面向用户的 agent，记忆不仅是事实 QA，还要服务于长期偏好、情绪状态和交互风格，但必须把检索准确率与最终回答正确率分开监控。
