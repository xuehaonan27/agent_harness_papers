# A Survey on the Memory Mechanism of Large Language Model based Agents

- 原 PDF：[`papers/C_Context_Memory/245_a_survey_on_the_memory_mechanism_of_large_language_model_based_agents.pdf`](../../papers/C_Context_Memory/245_a_survey_on_the_memory_mechanism_of_large_language_model_based_agents.pdf)

## 核心一句话

这篇综述把 LLM agent 记忆系统拆解为来源、形式、操作和评估四个维度，并给出“写入-管理-读取”统一框架，说明记忆是 agent 自演化和长期交互的核心模块。

## 解决的问题

LLM agent 记忆相关工作分散在对话、游戏、推荐、代码、工具使用和多 agent 场景中，缺少统一术语与分类。没有清晰框架时，工程系统容易把记忆简化成“历史消息”或“向量库”，忽视写入策略、管理策略、读取策略和评估方法的差异。

## 核心思想

论文先区分狭义记忆与广义记忆。狭义记忆只来自同一 trial 的历史交互；广义记忆还包括跨 trial 经验和外部知识。agent 与环境交互可抽象为：观察经写入函数 `W` 变为记忆，记忆管理函数 `P` 处理旧记忆和新记忆，读取函数 `R` 根据下一步上下文检索相关记忆，最终驱动 LLM 行动。

形式化地，记忆不是一个被动日志，而是夹在观察、策略和动作之间的可组合算子：`W` 决定哪些 observation 进入 `M`，`P` 决定如何压缩、合并、反思或遗忘，`R(M, context)` 决定下一步 prompt 中实际暴露的子集。因此同样是“有 memory”，完整对话拼接、摘要、经验库、外部知识检索和参数编辑在论文框架里属于不同实现点，不能直接等价比较。

## 方法/算法精华

实现维度一是 memory sources：inside-trial information、cross-trial information、external knowledge。inside-trial 适合当前任务连续性，cross-trial 支持从成功/失败经验中学习，external knowledge 扩展知识边界并缓解过时知识。

维度二是 memory forms：textual memory 和 parametric memory。文本记忆可解释、易写入、易编辑，包括完整交互、近期交互、检索交互和外部知识；但受上下文长度、成本和位置偏差限制。参数记忆通过 fine-tuning 或 knowledge editing 注入模型参数，读取高效、信息密度高，但写入成本高、可解释性弱、在线更新困难。

维度三是 memory operations：writing、management、reading。写入决定从噪声观察中保存什么；管理包括合并、反思、遗忘，负责生成高层抽象并控制冗余；读取通过相似度、重要性、时间或 SQL/tool 查询等方式把相关记忆放入 prompt。

论文表格还把应用侧分成个人助理/对话、游戏与具身智能、推荐、代码与工具、多 agent、科学与医疗等场景。这个分类有工程意义：对话记忆更重用户画像和一致性，游戏/具身任务更重时空状态和行动后果，代码 agent 更重可执行错误和跨任务经验，多 agent 更重共享记忆、角色私有记忆与通信边界。

## 实验与发现

综述本身不提出新模型实验，而是总结评估范式。直接评估把记忆模块当独立组件，关注 coherence、rationality、result correctness、reference accuracy、时间和硬件成本。间接评估通过下游任务体现记忆价值，包括长期对话的一致性/参与度、多源问答、长上下文任务、游戏成功率和探索度等。

一个重要结论是：间接任务容易使用已有 benchmark，但性能受模型、规划、工具等多因素影响；直接评估更能隔离记忆模块，却缺少开源标准 benchmark。论文还强调，完整交互拼接成本高且不鲁棒，已知长上下文位置偏差会影响记忆利用。

## 局限/适用边界

综述发表于 2024 年 4 月，未覆盖后续 Mem0、A-Mem、Zep 等更多生产化或 agentic memory 结果。分类以文本 agent 为主，对多模态、隐私、安全、合规删除、并发写入和企业级运维指标覆盖有限。参数记忆方向仍偏展望，缺少成熟可复用工程方案。

## 对 Agent Harness Engineering 的启发

设计 Harness 记忆层时，应把每条记忆标注来源：当前任务内、跨任务经验、外部知识；把形式标注为原文、摘要、结构化事实、向量、参数化适配；把操作拆成写入、管理、读取三个可测试接口。评估要同时包含模块级指标和任务级指标，例如检索证据 F1、答案正确率、延迟、token 成本、记忆污染率、遗忘/更新正确率。该综述提供了 agent 记忆需求文档的基本骨架。
