# Memory for Autonomous LLM Agents: Mechanisms, Evaluation, and Emerging Frontiers

## 原 PDF 链接

https://arxiv.org/pdf/2603.07670

## 核心一句话

Agent memory 应被看成写入、管理、读取的 POMDP 式闭环，并用下游 agentic utility、成本、忠实性和治理指标共同评测，而不是只测静态召回。

## 解决的问题/评测对象

这是一篇面向 2022-2026 年 LLM agent memory 的综述，评测对象包括记忆机制、记忆架构和 memory benchmark 的设计有效性。

## 核心思想

论文将 agent memory 形式化为：agent 在每步接收输入 `x_t`，通过 `R(M_t, x_t)` 读取记忆并采取行动，之后用 `U(M_t, x_t, a_t, o_t, r_t)` 更新和管理记忆。记忆相当于 POMDP 中的 belief state；关键不是数据库能否查到事实，而是能否在预算内保留足够历史统计量以支持后续行动。

## 方法/指标/基准设计精华

- 形式化输入/输出：每步输入为当前 observation/user input、目标、环境反馈和已有 memory store；`R(M_t, x_t)` 输出被注入上下文的记忆，policy 输出 action，`U(M_t, x_t, a_t, o_t, r_t)` 输出更新后的 `M_{t+1}`，包括写入、合并、压缩、删除和索引更新。
- 三维 taxonomy：时间范围（working、episodic、semantic、procedural memory）、表示基底（context text、vector store、structured store、executable repository、hybrid store）、控制策略（heuristic、prompted self-control、learned control）。
- 五类机制：上下文内压缩、检索增强外部存储、反思式自改进、层级/虚拟上下文、策略学习式记忆管理；另讨论参数化记忆。
- 五个设计目标存在张力：utility、efficiency、adaptivity、faithfulness、governance。
- 评测栈建议四层：任务有效性（成功率、事实正确率、计划完成率）、记忆质量（retrieved-record precision/recall、矛盾率、过期分布、关键事实覆盖率）、效率（延迟、memory token、检索次数、存储增长）、治理（隐私泄漏、删除合规、访问越权）。

## 实验与发现

综述归纳了 LoCoMo、MemBench、MemoryAgentBench、MemoryArena 等 benchmark 的共同结论：长上下文不是记忆；RAG 通常优于纯长上下文，但瓶颈转向检索质量、陈旧/离题记录和选择性遗忘；多数 benchmark 不系统报告效率；跨 session 一致性仍欠评估。LoCoMo 测最多 35 个 session、300+ turns 的长期对话记忆；MemBench 区分 factual/reflection memory 及参与/非参与设置；MemoryArena 把记忆放进 web navigation、planning、search、formal reasoning 等行动环境。论文引用 MemoryArena 结果指出，在主动记忆 agent 换成长上下文 baseline 后，多 session 任务完成率可从 80% 以上降到约 45%，说明 memory architecture 的影响可能大于模型 backbone 差异。

## 局限/适用边界

论文是综述而非统一实证复现；不同 benchmark 的设置、指标和模型版本不可直接横比。许多工程建议仍依赖当前外部记忆系统的经验，尚缺统一 harness 验证。

## 对 Agent Harness Engineering 的启发

评测 memory agent 时要把写入策略、检索策略、压缩/合并模块拆开做 ablation，并记录每次 write/read/update/delete。Harness 不能只存最终答案，应能回放 memory 操作、计算 stale/contradiction/latency/storage 指标，并纳入删除、隐私和访问控制测试。
