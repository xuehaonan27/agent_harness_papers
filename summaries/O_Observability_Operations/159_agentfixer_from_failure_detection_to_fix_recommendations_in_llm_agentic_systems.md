# AgentFixer: From Failure Detection to Fix Recommendations in LLM Agentic Systems

**原 PDF 链接**：[159_agentfixer_from_failure_detection_to_fix_recommendations_in_llm_agentic_systems.pdf](../../papers/O_Observability_Operations/159_agentfixer_from_failure_detection_to_fix_recommendations_in_llm_agentic_systems.pdf)

## 核心一句话

AgentFixer 把 agent 可靠性验证从“发现失败”推进到“分类、定位根因并给出修复建议”的工程闭环。

## 解决的问题

生产 agent 系统常因 schema 不一致、JSON 解析失败、prompt 矛盾、planner 偏航和跨 agent 状态不一致而中断。论文指出解析类事件在观测的生产 agent 失败中约占 38%，是最大单类故障来源。零散 regex 或临时 prompt tweak 无法形成可复用质量保障。

## 核心思想

系统构建 15 个失败检测工具和 2 个根因分析模块，覆盖输入、系统 prompt、输出、token 异常、代码语法和跨阶段一致性。轻量规则负责确定性格式与语法问题，LLM-as-a-judge 负责语义合规、推理动作一致性和 prompt 质量判断。

## 方法/系统/算法精华

AgentFixer 的输入是每次 LLM 调用的 system prompt、user input、LLM output、agent/workflow 上下文和可选成功对照轨迹；输出是 violation indicator、严重级别、mismatch 报告、受影响 agent、根因解释和修复建议。检测器包括输入 schema/指令/格式违规、prompt 内部矛盾、few-shot 覆盖不足、边界条件缺失、输出 schema/指令/格式违规、异常 token、重复 token、Python AST 语法检查、信息一致性和 reasoning-action mismatch。规则型工具处理 JSON/schema/AST/regex 等确定性问题；LLM-as-a-judge 工具处理 prompt 矛盾、instruction compliance、reasoning-action alignment 等语义问题。根因分析分两类：LLM-RC 直接分析单条失败轨迹；T-RC 聚合 15 个检测器输出，按 agent、失败类型和严重级别做层次化归因，必要时比较同一任务的成功/失败轨迹。

## 实验与发现

论文在 IBM CUGA 上分析 AppWorld 24 个任务和 1,940 次 LLM 调用，每个调用都关联到具体 agent 执行。GPT-4o 解 14/24，Mistral 解 10/24，LLaMA 4 解 8/24；检测器暴露 controller indexing error、planner misalignment、schema non-compliance、错误字段名和 prompt 缺少边界条件等系统性问题。对 WebArena GitLab 子集做验证驱动 prompt 改进后，GPT-4o pass@3 从 47% 到 50%，LLaMA 4 从 38% 到 42%，Mistral 从 35% 到 42%。成功/失败轨迹对比在 26 对样本中 12 对提供更好根因解释，且没有比单轨迹更差的情况。

## 局限/适用边界

许多检测器依赖 LLM judge，存在偏差、成本和一致性问题。检测率高不等于故障率高，minor issue 需要分级避免告警疲劳。该框架在 CUGA 上验证较多，迁移到不同 agent 架构时需要重写 schema、角色和检查策略。

## 对 Agent Harness Engineering 的启发

Harness 应把 validation 作为在线质量平面：每次调用都能检查输入、prompt、输出、工具前后置条件和跨 agent 状态。更重要的是记录修复建议与实际改动效果，把评测、observability 和 prompt/代码演进连接成持续改进系统。
