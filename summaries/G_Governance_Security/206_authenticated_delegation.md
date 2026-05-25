# Position: AI Agents Need Authenticated Delegation

## 核心问题

这是一篇立场论文，问题模型不是单次攻击，而是代理代表用户与第三方服务、其他代理或人类互动时的身份与授权缺口。第三方需要验证三件事：交互方确实是 AI agent；它代表哪个人或组织；它被授权做哪些具体动作。没有这种可验证委托，服务只能把代理当完整用户、普通 bot 或不可识别脚本，导致过权访问、责任不清、人格冒充和上下文边界混淆。

## 机制与输入输出

论文提出 authenticated delegation。输入是用户身份、agent 身份、任务意图、资源范围、时间/上下文限制和第三方服务需要的 scope；输出是一份可审计的 delegation token 或 verifiable credential。凭证应包含 agent ID、系统属性、principal、授权动作、资源边界、上下文条件、有效期、签名和撤销/审计元数据。论文没有提出新密码学协议，而是主张扩展 OAuth 2.0、OpenID Connect、UMA、GNAP 或 W3C Verifiable Credentials。

## 关键流程

典型流程是：用户先向 OpenID Provider 认证；agent 作为独立 client 注册并获得可识别身份；用户或授权服务器把自然语言意图转成结构化 scope；用户复核后签发 delegation token；第三方 resource server 验证 token、签名、有效期和 scope 后，只允许 agent 在授权范围内行动。例如一个旅行代理可以读取日历、查询航班、在预算上限内预订，但不能访问全邮箱或复用用户完整登录态。

论文特别区分自然语言权限和安全边界。自然语言适合表达意图，例如允许访问某项目目录但禁止财务文件夹；LLM 可辅助翻译为 XACML、SQL policy、API scope 或服务内 ACL。真正执行时必须使用结构化、可审计、可版本化的规则，并由用户或高信任组件复核，不能把原始自然语言提示直接当授权策略。

## 验证与论证

论文主要用安全论证和协议映射验证可行性，而不是实验。它逐项分析 OAuth/OIDC 的 client registration、authorization server、access token、delegation token 如何复用到 agent 场景，也讨论 VC 的隐私优势和 pairwise pseudonymous identifiers。法律部分用委托和代理责任说明为什么 third party 需要知道“谁委托了谁、委托到什么范围”。

## 局限

局限包括 OIDC 带来的重复登录、身份提供方隐私集中风险、协议复杂度、自然语言到策略翻译的不可靠，以及服务端是否正确执行 scope 的生态依赖。它也没有解决 agent 内部能力管理、被攻陷 agent 的行为约束和高风险动作的人机审批策略。

## 对 Agent Harness Engineering 的启发

Harness 不应只管理本地工具权限，还要支持“代表谁、凭什么、到何范围”的委托链。代理调用外部 API 时应携带 agent-specific credential，而不是复用用户全权 token；日志中应保留 principal、agent、scope、审批记录、token 版本、撤销状态和责任链。
