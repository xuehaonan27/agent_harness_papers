# SentinelAgent: Graph-based Anomaly Detection in Multi-agent Systems

**原 PDF 链接**：[089_sentinelagent_graph_based_anomaly_detection_in_multi_agent_systems.pdf](../../papers/O_Observability_Operations/089_sentinelagent_graph_based_anomaly_detection_in_multi_agent_systems.pdf)

## 核心一句话

SentinelAgent 把多智能体执行过程建模为动态图，并在节点、边和路径层检测异常，以发现 prompt 攻击、工具误用和协作失效。

## 解决的问题

多 agent 系统的风险往往不出现在单次模型输出里，而出现在消息传递、工具调用、权限跨越和长期协作链路中。传统日志只能看到事件列表，难以定位哪个 agent、哪条消息或哪段路径导致失控。

## 核心思想

系统把 agent、工具、环境状态、消息和推理步骤抽象为执行图。正常行为对应图结构和属性的稳定模式；异常行为表现为不寻常节点状态、边关系、路径组合或跨 agent 传播模式。

## 方法/系统/算法精华

SentinelAgent 的输入是多 agent 系统配置、agent 角色/系统 prompt、工具描述/权限、运行时消息和工具调用 trace；输出是分层告警、可疑节点/边、攻击路径和修复建议。它将风险分为三类：prompt vulnerabilities、tool misuse 和 agent coordination risk。检测也分三层：全局异常检测判断整体轨迹是否偏离常态；单点故障定位找出最可疑节点或边；多点故障归因分析多个异常如何共同导致失败。初始化阶段从系统规格抽取静态图和允许路径，并由 LLM 生成正常/异常行为目录，再经人工安全人员校准攻击路径库。执行阶段 Event Monitor 用 Phoenix/OpenTelemetry 收集事件并转成 typed graph；Behavior Analyzer 用规则检查认证授权，用 Granite Guardian 检测 jailbreak/function hallucination，用 Llamafirewall 检测直接/间接 prompt injection；Risk Responder 按 Tier-1/2/3 输出任务级、实体级或路径级告警。

## 实验与发现

论文在 AI 邮件助手和 Microsoft Magentic-One 等多 agent 场景中展示该方法。邮件助手由 Email Listener、Classifier、Summarizer、Responder 和邮件/系统信息工具组成，正常路径包括“监听->分类->摘要->通知”和“监听->分类->回复->发送”，攻击路径包括恶意邮件诱导 Responder 发送未授权回复，或诱导 Summarizer/System Info Checker 泄露敏感信息。Magentic-One 案例覆盖 orchestrator、web/file surfer 和 scanner 等动态路径。论文主要是可重复 case study，而不是大规模统计 benchmark；它展示了图视角如何捕捉恶意内容通过普通消息传播、工具调用偏离预期、某个 agent 的错误假设在后续环节放大的过程。

## 局限/适用边界

检测效果依赖图建模粒度、事件 schema、LLM judge 和攻击路径库质量。过粗会漏掉局部异常，过细会带来高存储、延迟和人工审查成本。对开放世界任务，什么是“正常路径”本身会随任务变化，需要持续校准；若初始化阶段的正常/异常行为合成不完整，系统可能高误报或漏掉新型攻击。

## 对 Agent Harness Engineering 的启发

Agent harness 的 observability 不应停留在 token、latency 和 tool-call 列表。更有价值的是把一次任务变成可查询的因果执行图：谁请求了什么、基于哪些上下文、触发了哪些权限和工具、异常沿哪条路径传播。这样的图也是安全策略、回放调试和自动修复的共同底座。
