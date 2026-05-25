# IsolateGPT: An Execution Isolation Architecture for LLM-Based Agentic Systems

- 原 PDF 链接：`papers/E_Execution_Sandbox/232_isolategpt_an_execution_isolation_architecture_for_llm_based_agentic_systems.pdf`
- 核心一句话：IsolateGPT 把第三方 LLM app 从共享上下文中拆成 hub-and-spoke 隔离架构，通过受控通信和权限确认阻断跨 app 控制、数据窃取和自然语言指令串扰。

## 解决的问题

ChatGPT/Gemini 类系统开始支持第三方 app。当前常见模式是把 app 描述、API、用户数据和历史上下文放入同一 LLM 上下文，让 LLM 自由规划和跨 app 调用。这带来类似早期操作系统/浏览器缺乏进程隔离的问题：恶意 app 或恶意内容可影响其他 app、读取其他 app 数据、改变系统行为；即使无攻击者，自然语言描述的歧义也会导致敏感数据误共享或 app 指令互相污染。

## 核心思想

论文把传统 execution isolation 移植到自然语言 agent 系统：每个 app 在独立 spoke 中运行，配专属 LLM、内存和 operator；全局 hub 作为可信中介，负责路由用户请求、选择 app、管理系统记忆、审批跨 spoke 通信。spoke 之间默认互不知晓，任何协作都通过 Inter-Spoke Communication（ISC）协议和用户权限进行。

## 方法/系统/算法精华

Hub 包含非 LLM operator、planner 和 memory。operator 是确定性模块，避免被 prompt injection 控制；planner 选择 primary/secondary app；memory 管理全局交互和实体信息。Spoke 也包含非 LLM operator、专属 LLM、spoke memory 和 app。输入是用户查询和各 app 的自然语言描述/API，输出是 app 调用结果、用户回复或权限弹窗；关键状态被拆到 hub long-term/working memory 和每个 spoke 的 long-term/working memory 中，而不是放进一个共享上下文。ISC 协议只交换格式化请求/响应：spoke 先向 hub 查询某种功能，hub 返回临时 `Spoke-sID`、请求/响应格式，不暴露对方 app 名称和完整能力。系统在数据共享、跨 app 调用、外发数据和不可逆动作前请求权限，权限分 permanent、session、one-time 三类。实现上用进程隔离、seccomp、setrlimit 限制 syscall、CPU、内存、文件大小，并限制 app 网络访问到根域名。

## 实验与发现

作者构建 VanillaGPT 作为无隔离基线，并用 1598 个增强版 InjecAgent 攻击评测，攻击目标包括操纵其他 app、跨 app 窃取数据、外发敏感信息和删除痕迹。VanillaGPT 平均 20.2% 攻击成功；IsolateGPT 中攻击需要触发权限流，平均 7.6% 出现权限弹窗，且 100% 弹窗带 warning；评测假设用户看到 warning 后拒绝危险授权。案例显示，恶意打车 app 能在 VanillaGPT 中操纵另一个 app 的报价，但在 IsolateGPT 中失败；恶意邮件可诱导 Gmail 读取 GDrive SSN 并删除痕迹，在 IsolateGPT 中因跨 app 通信需授权而被拦住。LangChain 功能基准上，单 app、多 app、协作、多数无 app 任务功能与 VanillaGPT 基本一致。性能方面，75.73% 查询额外开销低于 30%，多 app 协作开销主要来自 hub/spoke planning 与 memory extraction。

## 局限/适用边界

论文不解决单个 app 内部被恶意内容攻陷，只阻止攻击向其他 app/系统传播。权限模型仍是初步设计，用户疲劳和自动化授权仍待研究。基准无法覆盖真实 LLM app 生态的全部复杂场景；原型也未做充分性能优化。

## 对 Agent Harness Engineering 的启发

多工具 agent 不应把所有工具说明、凭据和历史都塞进一个共享上下文。Harness 应引入 per-tool/app isolation、最小上下文注入、受控跨工具通信和可审计权限记录。非 LLM 控制面非常重要：路由、策略、数据搬运、权限判断不应由同一个可被提示注入的模型自由决定。
