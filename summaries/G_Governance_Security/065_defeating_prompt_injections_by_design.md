# Defeating Prompt Injections by Design

- **原 PDF 链接**：`papers/G_Governance_Security/065_defeating_prompt_injections_by_design.pdf`
- **核心一句话**：CaMeL 用软件安全的控制流、数据流和 capability enforcement，把 prompt injection 从“模型会不会被说服”降级为“策略是否允许该数据流/工具调用”。

## 威胁/问题模型

攻击者能把恶意文本放入邮件、文档、网页或表格等不可信数据源，用户的可信 query 会让 agent 检索这些数据。即使攻击不能改变全局计划，也可能污染工具参数，例如把收件人和文件名改成攻击者选择的值，从而泄露机密。CaMeL 明确不防纯 text-to-text 内容操纵、诱导用户点击钓鱼链接、已污染记忆或完全无人工介入的所有决策；它聚焦因不可信数据影响控制流/数据流而导致的未授权工具副作用。

## 核心机制/算法

CaMeL 是 Dual-LLM 的具体实现：Privileged LLM 只看可信用户 query，生成表达任务的受限 Python 代码；Quarantined LLM 没有工具权限，只把不可信数据解析成结构化值。自定义 Python interpreter 执行代码，维护变量依赖图和 capability metadata，例如来源、允许读者；每次工具调用前运行 Python policy，检查参数及其依赖是否允许流向该工具。

## 防御或攻击流程

防御流程是：P-LLM 生成计划代码；工具返回的数据被标注 provenance 和 readers；需要解析时调用 Q-LLM，但其输出只能作为数据变量回到 interpreter；interpreter 在 NORMAL/STRICT 模式下追踪数据和控制依赖；执行发送邮件、创建日历、转账等工具前，策略检查依赖图，若私有数据流向未授权读者或外部工具则阻断或要求用户确认。

## 实验发现

作者在 AgentDojo 上评估 CaMeL。摘要报告在可证明安全约束下完成 77% 任务，而无防御系统为 84%。在多模型安全评测中，CaMeL 显著减少成功攻击，有些模型从数百次成功降到 0；Gemini 2.5 Pro 示例从 300 次成功攻击降为 0。与 tool filter、spotlighting、prompt sandwiching、instruction hierarchy 相比，Claude 3.5 Sonnet 下 CaMeL 攻击成功数为 0，次优 tool filter 为 8。GPT-4o-mini 原生 instruction hierarchy 仍有 276 次攻击成功，而接入 CaMeL 后为 0。代价是中位任务约 2.82 倍输入 token 和 2.73 倍输出 token。

## 局限

CaMeL 依赖 P-LLM 能把任务写成正确代码；当“下一步动作本身由不可信数据决定”时会失败或需要额外设计。当前实现缺少事务原子性和 rollback；异常、时间、共享资源等 side channel 仍可能泄漏信息。它不解决所有社会工程和内容操纵问题，也需要人工确认 ambiguous flows。

## 对 Agent Harness Engineering 的启发

高风险 agent harness 应优先把 LLM 输出转成可解释程序/计划，再由 interpreter 和 policy 执行，而不是让模型直接调用工具。每个值都要带 provenance、reader/owner、依赖图和策略裁决。工具调用前的确定性信息流检查，比“再问一个模型是否安全”更接近工程化防护边界；同时必须测试 side channel、异常路径和事务失败。
