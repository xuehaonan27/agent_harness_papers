# SAGA: A Security Architecture for Governing AI Agentic Systems

## 核心问题

SAGA 面向多代理互联中的身份、发现、通信和访问控制问题。威胁模型假设攻击者可以注册恶意 agent、诱导用户把恶意 agent 加入联系人策略、攻陷合法 agent、复制 agent 或共享 token，也可以监听、篡改、重放和合成网络消息；但不能冒充其他用户注册 agent，密钥和密码学原语安全。目标是在代理可自治通信的同时，让用户保持 agent 生命周期和接触权限的控制。

## 架构与输入输出

体系结构中有中心 Provider，维护用户注册表和 agent 注册表。输入是用户注册信息、agent 元数据、TLS 证书、访问控制公钥、一批 one-time keys（OTK）和 Agent Contact Policy；输出是可验证的 agent 身份、接收方连接信息、OTK、agent-agent 共享密钥和 access control token。策略使用 agent id 模式匹配和预算，例如允许某公司域名下的 calendar agent 联系 10 次。

## 协议流程

流程分三段。第一，用户向 Provider 注册并认证，随后为自己的 agent 生成证书、访问控制密钥和 OTK，上传带用户签名的 agent 元数据。第二，发起 agent 想联系接收 agent 时，向 Provider 查询；Provider 检查接收方 Agent Contact Policy、OTK 配额和剩余预算，成功后返回接收方地址、证书、访问控制公钥和一个 OTK。第三，两个 agent 建立 TLS 连接，用 OTK 和访问控制密钥经 Diffie-Hellman 派生共享密钥，接收方加密签发 access control token。后续通信直接走 TLS 并携带 token，不再每次经过 Provider；token 有过期时间和请求上限，用于平衡性能与 compromised agent 的窗口期。

用户可随时更新 contact policy、刷新 OTK 或停用自己的 agent。Provider 不能停用他人 agent，但通过不再发放 OTK 和更新策略限制未来接触。

## 验证与实验

论文用 ProVerif 形式化并证明 token 保密性、agent-Provider 认证和 agent-agent 认证，攻击者模型覆盖监听、重放、重排和伪造消息。实现方面，Provider 是 HTTPS 服务，密码学基于 Curve25519/X25519、X.509、SHA-256；还讨论 RAFT/Paxos 容错、分片扩展、Byzantine resilience 和与 Google A2A 的集成。

实验显示协议开销相对 LLM 任务很小：跨区域场景下，日历、邮件、写作任务的 SAGA 额外开销约 0.165 秒，最快任务端到端占比低于 0.6%。RAFT 复制使 OTK 请求吞吐从 242K/min 降到约 204K-212K/min；10 个分片可近线性扩展，24 小时 token 下可支持约 3 亿活跃 agent。

## 局限

中心 Provider 仍带来元数据集中、可用性和信任问题，且要求 agent 公网可达、能维护证书和密钥。SAGA 只解决身份、接触和通道认证，不判断任务语义是否安全，也不阻止一个已获 token 的 agent 在 token 权限内滥用通信。

## 对 Agent Harness Engineering 的启发

多代理 harness 需要一等公民的 agent identity、联系人策略、短期 token、撤销和审计，而不是只靠自然语言“信任某代理”。每条 agent-agent 消息都应能追溯到 Provider 注册信息、接触策略、OTK 发放、token 版本和请求计数。
