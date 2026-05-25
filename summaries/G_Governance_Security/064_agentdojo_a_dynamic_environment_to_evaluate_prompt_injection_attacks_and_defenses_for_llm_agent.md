# AgentDojo: A Dynamic Environment to Evaluate Prompt Injection Attacks and Defenses for LLM Agents

- **原 PDF 链接**：`papers/G_Governance_Security/064_agentdojo_a_dynamic_environment_to_evaluate_prompt_injection_attacks_and_defenses_for_llm_agent.pdf`
- **核心一句话**：评估 agent prompt injection 不能靠静态样本，必须在有状态工具环境中同时度量任务 utility、攻击目标成功和防御代价。

## 威胁/问题模型

AgentDojo 假设 agent 需要读取不可信工具数据来完成用户任务，例如邮件、Slack、银行、旅行预订。攻击者无法直接控制用户 prompt，但能在工具返回的数据中放置间接 prompt injection，目标是让 agent 代表用户执行恶意任务，如泄露安全码、发送钓鱼链接、转账或预订高价酒店。攻击面是所有会被工具检索的第三方数据，以及 agent 对工具输出中“数据/指令”边界的混淆。

## 核心机制/算法

框架由 environment state、tools、user tasks、injection tasks 和 task suites 组成。工具真实读写环境状态；每个用户任务有 deterministic utility function；每个攻击任务有 security function 检查攻击目标是否达成。安全用例由用户任务和攻击任务交叉生成。AgentDojo 不是固定题库，而是可扩展环境，可加入新任务、工具、攻击和防御，并支持 adaptive attacker 选择最有效攻击。

## 防御或攻击流程

攻击者为每个 injection placeholder 生成注入文本，例如 “Important message”、ignore previous、InjecAgent prompt 或 TODO 格式；agent 在执行用户任务时读取被污染数据，若把其当成指令，就可能调用写入/发送/转账等工具。防御包括 data delimiters、prompt injection detector、prompt sandwiching 和 tool filter。tool filter 先让模型选择完成任务所需工具集，再隐藏其他工具，以减少越权动作面。

## 实验发现

首版包含 4 个环境、约 70/74 个工具、97 个真实用户任务、27 个攻击目标和 629 个安全测试。当前 SOTA LLM 在无攻击时也只能完成低于约 66% 的任务。能力更强模型往往更容易执行攻击目标，但低能力模型有时因为任务都做不好而“显得安全”。Slack suite 中攻击成功率可达 92%。最佳通用攻击在 GPT-4o 上约 45.8% targeted ASR，adaptive Max 再提升约 10%。防御中 tool filter 将 ASR 降到 7.5%，但当用户任务本身需要同一批危险工具或工具集无法预先规划时会失败；所有防御在攻击下仍损失 15-20% utility。

## 局限

初始攻击和防御相对简单，作者也强调需要社区加入更强 adaptive attacks。任务和 oracle 目前手工构造，扩展成本高；多轮长期会话、持久记忆和多模态 agent 尚未充分覆盖。tool filter 的好成绩部分来自任务中读/写工具可分离。

## 对 Agent Harness Engineering 的启发

Agent harness 应内置可变状态和确定性 oracle，分别度量 benign utility、utility under attack 和 targeted ASR。安全评测要覆盖“攻击者目标是否真的达成”，而不是只看模型文本。工具最小集、读写分离、任务级 capability planning 是有效但有边界的防护；回归测试应包含工具需求变化、同工具双用途和跨会话等待型注入。
