# ETDI: Mitigating Tool Squatting and Rug Pull Attacks in MCP

- **原 PDF 链接**：`papers/G_Governance_Security/039_etdi_mitigating_tool_squatting_and_rug_pull_attacks_in_model_context_protocol_mcp_by_using_oaut.pdf`
- **核心一句话**：MCP 工具生态的关键风险不是模型是否听话，而是工具身份、定义、权限和版本是否可验证、可撤销、可重新授权。

## 威胁/问题模型

标准 MCP 允许 host/client 发现 MCP server 暴露的工具、资源和提示，但工具定义通常只是名称、描述和 JSON schema，缺乏真实性和完整性证明。论文聚焦两类攻击：Tool Poisoning/Tool Squatting，即恶意工具伪装成可信工具；Rug Pull，即用户批准后，工具服务端行为或权限悄悄改变而不触发重新同意。攻击面包括工具名、描述、provider 声明、schema、后端 API 合约、权限提示和工具链调用顺序。

## 核心机制/算法

ETDI 为 MCP 增加安全工具定义层：工具提供方对完整工具定义进行数字签名；定义包含不可变版本、schema、权限/作用域和可选后端 API 合约 hash；客户端在展示给用户或 LLM 前验证签名和版本。OAuth-enhanced ETDI 用 OAuth 2.0/JWT/JWS 表达工具身份、版本绑定和 scope。进一步结合 PBAC，用 OPA、Cedar 或 Amazon Verified Permissions 在运行时根据 principal、action、resource、context 做细粒度授权。

## 防御或攻击流程

防御流程是：工具发布时生成签名定义；client 发现工具后验证 provider 公钥、定义 hash、版本号和权限；首次使用或版本/权限变化时要求用户重新批准；调用时检查 OAuth token 和 scope；高风险资源访问再交给策略引擎裁决。对工具链，还可做 call stack verification，阻断未授权链式调用、权限提升、循环调用、过深调用和速率滥用。

## 实验发现

论文主要是架构与安全分析，并给出伪代码和原型链接，而非大规模实证实验。分析认为签名定义可让简单冒名变得不可行，版本化和 hash 可暴露 rug pull，OAuth scope 能把批准与具体版本/能力绑定，PBAC 则弥补静态 scope 对时间、用户属性、请求目的和资源敏感度表达不足的问题。

## 局限

ETDI 引入新的信任根：密钥、IdP、策略引擎、客户端验证逻辑都必须可靠。远程 PDP 调用会增加延迟，策略编写和用户重授权 UX 较复杂。若合法 provider 私钥泄漏、策略上下文被伪造、client/server 绕过策略检查，安全性会下降。生态采用和标准化是最大边界。

## 对 Agent Harness Engineering 的启发

Agent harness 的工具层应按供应链管理：工具定义必须签名、版本化、声明权限和数据访问范围；每次工具调用都要记录工具身份、版本、scope、策略裁决和调用栈。模型看到工具描述前应完成验证，不能把未验证自然语言描述直接放进 planner context。对于 MCP/插件市场，测试项要覆盖同名工具、定义漂移、scope 扩张、链式权限提升和撤销传播。
