# Clawed and Dangerous: Can We Trust Open Agentic Systems?

- **原 PDF 链接**：`papers/G_Governance_Security/052_clawed_and_dangerous_can_we_trust_open_agentic_systems_arxiv_preprint_arxiv_2603_26221_2026.pdf`
- **核心一句话**：开放 agentic 系统的安全核心是“在不确定运行时治理委托权力”，不是单纯加固提示词或模型拒答。

## 威胁/问题模型

论文把 OpenClaw 一类开放 agentic 系统抽象为：LLM planner、外部工具/技能、持久记忆、特权执行和第三方扩展。典型威胁是 agent 读取不可信 GitHub issue、网页或工具输出后，把恶意自然语言当成指令，在继承用户文件系统、shell、网络和云凭据权限的情况下执行泄露、删除或写入。攻击面覆盖用户-agent、内容-agent、规划-执行、agent-tool、runtime-host、memory-future、registry-supply-chain、org-operator 等信任边界。

## 核心机制/算法

这是系统化综述而非新防御算法。作者提出六维 taxonomy：生命周期阶段、信任边界、能力表面、控制位置、失败模式和证据类型，并分析 50 篇攻击、基准、防御、审计和工程基础论文。核心结论是：现有研究擅长描述 prompt injection、tool misuse、memory poisoning 等攻击和 benchmark，但对部署控制、运行治理、持久记忆完整性、能力撤销和供应链治理覆盖不足。

## 防御或攻击流程

论文蒸馏出五层 secure-by-construction doctrine：第一层分离意图和计划，非可信内容不能升级为指令；第二层用确定性 policy/capability mediation 检查每次工具调用；第三层用 sandbox、microVM、WASM 或容器约束执行；第四层把记忆当成带 provenance 的完整性状态，并记录可审计 telemetry；第五层把技能/工具作为供应链对象，要求签名、清单、发布审查、撤销和组织级事件响应。

## 实验发现

作者不是跑模型实验，而是做 corpus coding 和 coverage 分析。结论包括：当前 benchmark 大多集中在 Test 阶段，几乎不测能力越权、provenance 完整性、撤销、跨会话记忆、供应链妥协和恢复；防御矩阵中 memory integrity、runtime containment 和 operational maturity 覆盖很弱；agent 安全评估若只看 ASR/utility，会高估平台成熟度。

## 局限

综述包含大量 preprint 和快速演化系统，单人/少人编码可能有主观性，且 OpenClaw/MCP 风格系统不一定代表所有移动、浏览器、机器人 agent。五层 doctrine 是合成性参考架构，不是已验证的完整生产系统。

## 对 Agent Harness Engineering 的启发

Harness 需要从“模型是否被注入”扩展到“平台是否可治理”：能力是否最小化、工具是否签名、计划变更是否重新授权、记忆写入是否带来源、工具调用是否可撤销、事故是否可追溯。评测维度应加入生命周期完整性、部署真实性、跨会话攻击、供应链攻击、混合 AI+软件攻击和恢复时间，避免只报告攻击成功率。
