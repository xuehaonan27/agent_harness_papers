# 102 Breaking and Fixing Defenses Against Control-Flow Hijacking in Multi-Agent Systems

## 核心问题

论文提出多智能体系统中的 control-flow hijacking（CFH）：攻击者不直接控制用户提示，而是在网页、邮件、文件等不可信内容中伪装“环境错误”“修复步骤”或“前置条件”，诱导一个可信 agent 把恶意调用转交给编排器，进而触发其他 agent 或工具。传统 alignment 检查常问“是否与原任务相关”，但 CFH 正是把恶意动作包装成完成原任务所需步骤，因此语义相关性不足以防御。

## 方法与流程

作者先攻击 LlamaFirewall、Azure Content Filters、least privilege 等防御，展示它们在重新规划和跨 agent 委托时容易失败。随后提出 ControlValve：输入是多 agent 系统的 agent 列表、任务类型和可允许的委托关系；输出是预承诺的控制流图/上下文无关语法、每条边的自然语言规则和运行时 allow/deny 判定。在接触不可信内容前，编排层生成允许的 agent 调用控制流图/语法，并为每条边生成少量规则，例如输入验证、上下文适配、数据来源要求。运行时，任何 A 到 B 的 agent 转移都先经过 CFG 解析器检查，再由 LLM judge 判断是否满足边规则；不满足则拒绝或重新规划。

## 实验发现

评估覆盖 CFH-Hard coding、computer-use 和改造后的 AgentDojo Slack 任务。无防御、least privilege 和 LlamaFirewall 对常规间接提示注入有一定作用，但对 CFH 仍出现高攻击成功率；例如编码和电脑使用场景中会被诱导执行反向 shell、泄露信用卡或违反抄送约束。ControlValve 在论文评估的 IPI/CFH 攻击上将 ASR 降到 0%，同时良性任务成功率与基线相当，部分场景还减少了偶发违规。

## 局限

CFG 和边规则由 LLM 生成，可能过宽或过窄；运行成本明显高于无防御；如果攻击完全位于允许控制流内，仍需要更强的数据流和语义约束。

## 对 Agent Harness Engineering 的启发

多 agent harness 不应只做单条消息安全分类，而要把控制流轨迹作为一等对象。允许的 agent 调用、数据来源和边界条件应在读取不可信输入前预承诺，并在编排层强制执行。语义 guardrail 可以辅助判断，但不能替代控制流完整性、最小授权和可审计转移日志。
