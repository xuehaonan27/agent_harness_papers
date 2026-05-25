# Progent: Programmable Privilege Control for LLM Agents

## 核心问题

Progent 针对间接提示注入下的代理越权问题。威胁模型假设用户初始任务是可信的，但代理运行中读取的邮件、网页、文件等环境内容可能被攻击者污染。攻击者诱导代理调用本不需要的工具，或用错误参数调用工具，例如把邮件摘要任务变成数据外传。作者指出，安全需要确定性，而 LLM 的计划与解释是非确定性的；因此防御点应放在结构化 tool call 上。

## 机制与输入输出

Progent 的输入是用户任务、工具集合、工具 schema、每一步 tool observation 和代理提出的 tool call；输出是允许执行的 tool call、被改写的 tool call、错误反馈，或需要审批的策略扩张请求。核心产物是一组符号化 privilege-control policy rule，规则约束工具名、参数、allow/forbid 效果和 fallback 行为。默认规则是未匹配即拒绝，且 forbid 优先于 allow。

## 关键流程

执行开始时，LLM policy generator 根据用户任务生成初始策略。每一步代理提出 tool call 后，Progent 先用当前策略做确定性匹配，违规时返回可操作错误让代理改计划。工具返回新上下文后，policy updater 可以提出新策略；但新旧策略必须由 Z3 SMT solver 比较允许动作集合。若新策略只是收窄权限，可自动应用；若扩张权限，则需要 approver 模块批准。这一性质称为 monotonic confinement：未经批准时代理行动空间只能缩小，不能被污染内容静默扩大。

Progent 还支持 generic policy 和多层策略优先级，用来表达组织级禁止项或用户级长期偏好。它有两种集成方式：开发者直接用库模式包住 agent loop，或把工具调用转发到 proxy server，从而接入 LangChain、OpenAI Agents SDK、OpenHands、AutoGen 等框架。

## 实验验证

实验覆盖 AgentDojo 和 ASB。Progent 在 AgentDojo 上把攻击成功率从 39.9% 降到 1.0%，在 ASB 上从 70.3% 降到 3.9%，同时保持较高任务完成率。与重复用户提示、spotlighting、tool filter、提示注入检测器相比，它更稳，因为它不依赖识别攻击文本，而是直接拒绝越权工具调用。消融显示，只用初始策略也能把 AgentDojo ASR 降到 2.5%；人工审批扩张可到 0%，但会增加人工成本。

## 局限

Progent 无法处理“在最小权限内作恶”的攻击，例如在授权候选里做偏好操纵或错误选择；也不约束纯文本输出风险。策略生成和更新本身依赖 LLM，复杂任务可能生成过窄或过宽的规则。SMT 比较要求工具参数能被符号化，难以直接覆盖自由文本、图像或长链推理语义。

## 对 Agent Harness Engineering 的启发

Harness 应把工具调用表示成可验证对象，支持任务级动态权限、参数级约束、策略差分审批和默认拒绝。检测攻击内容不是唯一防线；更可靠的是让每次外部副作用都经过确定性权限检查，并把策略版本、SMT 判定和审批记录写入审计日志。
