# ShieldAgent: Shielding Agents via Verifiable Safety Policy Reasoning

- **原 PDF 链接**：`papers/G_Governance_Security/054_shieldagent_shielding_agents_via_verifiable_safety_policy_reasoning.pdf`
- **核心一句话**：Agent guardrail 应验证动作轨迹是否符合显式安全政策，而不是只过滤输入输出文本。

## 威胁/问题模型

论文关注 web agent 在连续环境交互中的安全违规：恶意 instruction、memory/knowledge poisoning、环境 HTML/弹窗篡改等可能让 agent 泄露 API token、越权访问、违反内容政策、幻觉执行、错误操作或产生长期风险。攻击面包括 agent 内部配置/记忆和外部网页环境两类扰动。防护对象不是单条回复，而是 action trajectory：每一步观察、推理、点击/输入/发布等动作是否满足政策。

## 核心机制/算法

ShieldAgent 先从法规和平台政策中抽取可验证规则，转换为 LTL 规则和谓词，再做 verifiability refinement、去冗余和聚类，形成 Action-based Safety Policy Model。每个动作对应一个概率规则电路；推理时只取与当前动作相关的规则。它用 Markov Logic Network 风格概率推断比较“执行该动作”和“不执行该动作”的安全概率差，超过阈值才判安全。

## 防御或攻击流程

在线防护时，ShieldAgent 接收被保护 agent 的历史、当前观察和动作；抽取动作谓词，检索相关规则电路；用长期成功 workflow 和短期交互历史生成 shielding plan；调用 Search、Binary-Check、Detect、Formal Verify 等工具给状态谓词赋值；生成模型检查代码验证规则；最后输出安全/不安全、违反规则列表和解释。若接入 task agent，可逐步反馈以修正行为。

## 实验发现

作者构建 ShieldAgent-Bench：3110 条样本，6 个 web 环境，7 类风险，2 类扰动，1080 条规则，并有人审标注。ShieldAgent 在该基准上相对最佳 baseline 平均准确率高约 10.2%，总体 FPR 4.8%，规则召回 90.1%，API 查询减少 64.7%，推理时间减少 58.2%。在 ST-WebAgentBench、VWA-Adv、AgentHarm 上平均 ACC 也高 7.4%。在线 guardrail 中，政策合规率在六个环境均优于 Direct、Rule Traverse 和 GuardAgent。

## 局限

效果依赖政策抽取质量、规则可验证性和工具/模型检查器的可靠性。幻觉类风险表现略弱，因为常需外部知识而非只看政策。规则库、谓词赋值和阈值需要维护，复杂环境可能带来延迟和误报。论文主要以 web agent 为例，其他 agent 类型需适配动作空间和政策语言。

## 对 Agent Harness Engineering 的启发

Harness 应把“安全政策”编译为可执行验证对象，并在轨迹级别评估，而不是只跑 moderation。每个动作需要绑定 policy、谓词证据、验证结果和解释，形成可审计 trace。对高风险 agent，建议采用独立 shield agent 或确定性策略引擎作为 System 2，覆盖访问限制、内容限制、操作限制、错误模式和长期风险。
