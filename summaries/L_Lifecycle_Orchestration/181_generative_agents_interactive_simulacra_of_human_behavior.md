# Generative Agents: Interactive Simulacra of Human Behavior

## 原 PDF 链接

https://arxiv.org/pdf/2304.03442

## 核心一句话

Generative Agents 通过 memory stream、reflection、planning 和环境 grounding，让 25 个 LLM 驱动角色在 Smallville 沙盒中形成长期一致的个人行为和涌现社会行为，是 agent 生命周期管理、长期状态和反思机制的经典架构样本。

## 解决的问题/系统目标

论文要构建“可信的人类行为模拟体”：agent 不只对当前 prompt 做一次性反应，而要记住过去经历、形成关系、计划未来、对环境变化做出反应，并在多 agent 社会中产生信息传播、关系形成和活动协调。

系统目标是在一个类似 The Sims 的小镇 Smallville 中放入 25 个 agent，让用户可以观察、干预和用自然语言与 agent 互动，同时检验 memory、reflection、planning 对行为可信度的贡献。

## 核心思想

核心思想是把所有经历、计划和反思都表示成自然语言记忆，并让 agent 在每个行动前从长期记忆中检索相关片段。LLM 提供语言生成能力，harness 提供记忆流、检索、反思触发、计划分解、环境状态映射和行动循环。

这不是单次 prompt engineering，而是完整生命周期架构：观察进入 memory stream；重要经历触发 reflection；每日计划递归分解成小时级和分钟级行为；新观察会让 agent 继续计划或反应；对话和行动结果再写回记忆。

## 方法/架构/算法精华

Memory stream 是每个 agent 的长期数据库，记录自然语言 observation、creation timestamp 和 last access timestamp。检索分数由 recency、importance、relevance 三部分组成。Importance 由 LLM 以 1 到 10 的尺度评估，relevance 用 embedding 相似度计算，最终取能放进上下文窗口的 top memories。

检索公式是可实现的加权和：先把 recency、importance、relevance 分别 min-max 归一化到 `[0,1]`，再计算 `score = alpha_recency * recency + alpha_importance * importance + alpha_relevance * relevance`。recency 是随沙盒时间指数衰减的分数，importance 由 LLM 判断事件重大性，relevance 则是当前查询和记忆文本 embedding 的余弦相似度。

Reflection 是高层记忆。系统周期性检查最近事件的重要性总和，超过阈值后让 LLM 从最近 100 条记忆生成 salient questions，再检索相关记忆并归纳 high-level insights。反思本身也写回 memory stream，可形成 reflection tree。

Planning 先生成粗粒度日程，再递归拆成小时级和 5 到 15 分钟级行动。计划也写入 memory stream。Reacting 通过当前观察、agent 摘要和相关记忆判断是否继续原计划、调整计划或发起对话。Dialogue 则基于双方关于彼此的记忆和当前对话历史逐轮生成。

环境接口上，Smallville 被表示为树状结构：区域、子区域和对象。系统把结构化环境转成自然语言给 agent，agent 输出自然语言行动后，再由 sandbox server 映射为移动路径、对象状态更新和 JSON 状态变化。

## 实验与发现

受控评估通过“采访”agent 来测 self-knowledge、memory、plans、reactions、reflections。100 名人类评估者比较完整架构、三种消融和人类 crowdworker 条件。完整架构 TrueSkill 最高，均值 29.89；去掉 reflection 后降到 26.88；去掉 reflection 和 planning 后为 25.64；无 observation/reflection/planning 最低之一。各组件消融均显著降低可信度。

端到端评估中，25 个 agent 连续模拟两天，出现信息传播、关系形成和活动协调。Sam 竞选消息从 1 个 agent 扩散到 8 个，Isabella 情人节派对从 1 个 agent 扩散到 13 个。关系网络密度从 0.167 增至 0.74。派对场景中，单个初始意图导致 agent 邀请、装饰、约人、按时到场。

失败模式也很有价值：agent 有时检索不到关键记忆，有时根据部分记忆补全出未发生的细节；随着 agent 了解更多地点，选择行动地点会变得不符合常识；环境规范没有明确写入自然语言状态时，agent 会误判浴室容量、商店关门等规则；指令微调也让对话显得过度礼貌和合作。

## 局限/适用边界

实验时间尺度短，只有两天模拟；人类 baseline 只是 crowdworker 条件，不代表最强人类行为建模。系统成本很高，25 个 agent 两天模拟需要大量 token、时间和费用。

架构继承底层 LLM 的偏见、幻觉和鲁棒性问题。Agent 可能受到 prompt hacking、memory hacking 影响，被诱导相信不存在的过去事件。环境 grounding 依赖手工构建的小镇结构和自然语言状态描述，复杂真实环境需要更强感知与规则表示。

## 对 Agent Harness Engineering 的启发

这篇论文说明 agent harness 的核心不是 prompt，而是生命周期状态机。可靠 agent 需要观察写入、长期记忆、检索策略、反思触发、计划生成、计划重写、环境 grounding、行动执行和日志闭环。

Memory stream 的设计对工程很有启发：每条记忆应有时间、重要性、访问记录和证据来源；反思应保留引用的底层记忆，避免高层总结失去可追溯性；计划也应作为记忆参与后续检索。

环境接口同样关键。Agent 输出自然语言行动，但 harness 必须把它绑定到可执行空间、对象状态和物理约束。很多“幻觉”其实是环境 contract 欠明确。生产级 harness 应把地点、对象、权限、容量、开关状态、营业时间等规则显式暴露给 agent，并把执行结果回写为可检索记忆。
