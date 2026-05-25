# MemBench: Towards More Comprehensive Evaluation on the Memory of LLM-based Agents

- 原 PDF 链接：[`papers/V_Verification_Evaluation/213_membench_towards_more_comprehensive_evaluation_on_the_memory_of_llm_based_agents.pdf`](../../papers/V_Verification_Evaluation/213_membench_towards_more_comprehensive_evaluation_on_the_memory_of_llm_based_agents.pdf)
- 核心一句话：MemBench 用参与/观察两种场景、事实/反思两层记忆和 accuracy/recall/capacity/efficiency 四类指标，系统评测 LLM agent 记忆机制在长程交互中的可用性。

## 解决的问题/评测对象

论文评测对象是 LLM-based personal agent 的 memory module。已有记忆评测多聚焦事实记忆、参与式对话场景和下游任务效果，较少评估 reflective memory、观察者场景、读写效率和容量极限。现实 agent 既要记住用户显式事实，也要从多次交互中归纳偏好和情绪，并且可能只是旁观记录用户消息。

## 核心思想

MemBench 把记忆能力拆成两条轴：场景上有 participation scenario 和 observation scenario；内容层级上有 factual memory 和 reflective memory。再用时间推进方式模拟 agent 每轮写入和后续检索，避免把整个长上下文一次性塞给模型造成不真实的评测。

## 方法/指标/基准设计精华

数据构造从 500 个 user relation graphs 出发，图中包含用户 profile 及 relatives、colleagues、events、items、places。事实属性来自 profile 和事件，反思属性来自用户偏好；高层偏好从 MovieLens、Food、Goodreads 等推荐数据中抽取或由 GPT-4o-mini 总结，并映射到低层事实证据。对话按时间戳切分 session，session 内间隔短，跨 session 间隔较长。

Factual memory 包括 single-hop、multi-hop、comparative、aggregative、post-processing、knowledge-updating、single-session-assistant、multi-session-assistant。Reflective memory 包括 preference 和 emotion。数据规模为 PS-RM 3.5k sessions/questions/trajectories，PS-FM 51k sessions、39k questions、8k trajectories，OS-RM 2k，OS-FM 8.5k。

四类指标是：Memory Accuracy，所有问题做成多选以降低自由表达误判；Memory Recall，针对 retrieval-based memory 计算 Recall@10；Memory Capacity，观察记忆内容增长到一定阈值后 accuracy 是否陡降；Memory Efficiency，记录每轮读写耗时。评测还构造 noise memory，把单个测试平均扩展到 100k token 级别。

## 实验与发现

作者在 MemEngine 上实现七种机制：FullMemory、RetrievalMemory、RecentMemory、GenerativeAgent、MemoryBank、MemGPT、SCMemory，基础模型主要为 Qwen2.5-7B。

事实记忆上，10k 普通规模中 FullMemory、RetrievalMemory、RecentMemory 表现较好；到 100k 后 Full/Recent 因目标信息落出窗口而下降，RetrievalMemory 在 participation factual 100k 达 0.833、observation factual 100k 达 0.933。Retrieval Recall@10 在 10k/100k participation 为 0.776/0.749，observation 为 0.847/0.769。

反思记忆上，GenerativeAgent、MemGPT、MemoryBank 在小规模表现不错，但 100k 后大幅下降；RetrievalMemory 仍保持较好结果。效率差异很大：MemGPT 读取慢，MemoryBank 写入慢，在 factual observation 中 MemoryBank WT 可到 18.243 秒/操作。容量实验显示 SCMemory、MemGPT、GenerativeAgent、RecentMemory 随 token 增长会出现 accuracy 陡降。基础模型也显著影响记忆表现，GPT-4o-mini 多数情况下最好。

## 局限/适用边界

数据大量合成且结构化，用户 profile 和偏好映射与真实隐私、噪声、冲突、遗忘要求仍有距离。多选题降低评分噪声，但可能高估实际开放问答中的记忆可用性。Reflective memory 目前主要覆盖偏好/情绪，尚未覆盖复杂价值观、长期目标、关系变化和安全敏感记忆。Recall@10 只适合检索式机制。100k noise 设计可控，但不等同真实多任务记忆污染。

## 对 Agent Harness Engineering 的启发

记忆评测应显式区分“参与对话中写入的用户+agent 信息”和“旁观日志中写入的用户信息”，也要区分事实回忆、跨 session 推理、更新覆盖和反思归纳。Harness 不应只看最终任务成功率，还要记录 memory read/write latency、Recall@k、容量曲线和记忆污染。对生产 agent，RetrievalMemory 的强基线提示：先把可验证检索和证据定位做好，再谈复杂反思写入机制。
