# A Survey of Agent Interoperability Protocols: MCP, ACP, A2A, and ANP

- 原 PDF 链接：[https://arxiv.org/pdf/2505.02279](https://arxiv.org/pdf/2505.02279)

## 核心一句话

这篇综述把 MCP、ACP、A2A、ANP 放在同一互操作协议栈中比较，结论是它们分别覆盖工具接入、结构化消息、企业任务委派和开放网络发现，不能互相简单替代。

## 解决的问题/问题模型

Agent 系统需要跨工具、上下文、模型、组织和网络协作。单点集成可以解决 demo，但无法长期处理发现、鉴权、消息格式、任务生命周期、审计和安全边界。论文的问题模型是：不同互操作协议分别解决哪一层协作问题，它们的架构、通信方式、安全风险和适用场景有何差异。

## 核心思想

协议应按职责分层选型。MCP 适合 LLM 到工具/上下文的连接；ACP 适合结构化 agent 消息与会话；A2A 适合可信企业环境中的远程 agent 任务委派；ANP 适合开放互联网中的去中心化身份、发现和协商。

## 方法/系统/算法精华

MCP 采用 JSON-RPC 客户端-服务器模型，传输可基于 stdio、HTTP 或 SSE，核心对象包括 Tools、Resources、Prompts 和 Sampling，并有初始化、运行、关闭生命周期。论文把 MCP 的输入输出边界说得很窄：host/client 向 server 请求上下文、资源或工具调用，server 返回结构化结果或让 host 代为 sampling；它不是远程 agent 任务协议。主要风险包括安装器伪造、工具投毒、凭证泄露、沙箱逃逸、命令注入、manifest rug-pull 和跨服务器工具遮蔽。

A2A 围绕 user、client agent、remote agent 展开，核心概念包括 Agent Card、Skill、Task、Message 和 Artifact，通常用 HTTP JSON-RPC、SSE 或 push 通知实现任务委派。典型流程是 client 通过 `/.well-known/agent.json` 发现 Agent Card，检查技能、认证和输入输出规格，然后提交 Task；remote agent 通过 status message 和 Artifact 返回进展与产物。风险包括 agent card 伪造、任务注入、push 通道劫持、隐藏技能和孤儿资源。

ACP 更偏 REST/HTTP 消息协议，使用 MIME multipart 表达多模态消息，包含 Agent Detail、Discovery、Task Request、Message Structure 和 Artifacts，并支持 session、同步/流式响应和 OpenTelemetry。它的输入是带 session/context 的结构化 task request，输出是同步响应、流式事件或 artifact，因此更像 agent 应用之间的消息与观测协议。主要风险是元数据伪造、消息篡改、鉴权缺陷、会话劫持和配置漂移。

ANP 强调去中心化身份和开放网络发现，使用 DID、JSON-LD agent 描述、`.well-known/agent-descriptions`、OpenAPI/JSON-RPC 接口和自然语言接口，并支持元协议协商。它假设 agent 先验证身份和描述文档，再协商能否用某个协议/API 通信，适合开放网络上的 agent marketplace 或跨组织发现。风险包括身份冒用、未验证 agent、接口篡改、过期描述和孤儿标识符。

## 实验与发现

论文是综述，没有做统一基准实验。比较结论是：MCP 在工具和上下文注入上最成熟，但默认中心化且容易受 prompt/tool injection 影响；ACP 在多模态消息、session 和观测集成上较强，但依赖注册和控制面；A2A 适合企业内可信 agent 之间的任务与 artifact 协作；ANP 的开放发现和 DID 身份更适合跨组织开放网络，但协商成本和生态成熟度仍是挑战。作者给出的采用路线是先用 MCP 接工具/资源，再用 ACP 统一结构化多模态消息和会话，随后在可信环境引入 A2A 做任务委派，最后用 ANP 处理开放网络发现和去中心化身份。

## 局限/适用边界

作为综述，论文不提供性能数据或安全实验。协议本身变化很快，部分描述可能随版本演进而过期。安全建议多为威胁建模层面，缺少可执行的合规测试和互操作测试套件。

## 对 Agent Harness Engineering 的启发

Harness 设计应把协议平面拆开：工具调用、agent 消息、远程任务委派、身份发现和审计分别建模。MCP 不应被迫承载所有 inter-agent 语义；manifest、Agent Card、agent description 都应作为可签名、可缓存、可审计的契约对象。协议接入层需要 namespace、版本锁定、生命周期控制和安全策略。
