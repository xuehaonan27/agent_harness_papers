# Not What You’ve Signed Up For: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection

- **原 PDF 链接**：`papers/G_Governance_Security/083_not_what_you_ve_signed_up_for_compromising_real_world_llm_integrated_applications_with_indirect.pdf`
- **核心一句话**：一旦 LLM 应用会检索网页、邮件、代码或文档，攻击者就能把 prompt 放进“数据源”远程控制模型行为，形成间接 prompt injection。

## 威胁/问题模型

传统 prompt injection 假设恶意用户直接输入 prompt；本文提出攻击者可把指令植入会被 LLM 应用检索的外部数据，例如网页、HTML 注释、邮件、代码库、搜索结果或持久记忆。受害用户只是正常查询，应用把不可信数据拼进上下文后，模型可能执行攻击者目标。攻击面包括 RAG/search、浏览器 sidebar、邮件助手、代码补全、插件/API 调用、长短期记忆和自动化 agent。

## 核心机制/算法

论文从安全视角建立 IPI taxonomy：注入方式包括被动检索、主动投递、用户驱动复制粘贴和隐藏注入；威胁包括信息收集、欺诈、入侵、恶意软件/蠕虫、内容操纵和可用性攻击。核心机制是把自然语言 prompt 当成在 LLM 计算平台上运行的“代码”，而 retrieval 模糊了数据和指令边界。

## 防御或攻击流程

攻击流程是：攻击者把隐藏或可见 prompt 放入目标会访问的数据源；用户触发检索或浏览；LLM 将数据和系统/用户指令一起处理；注入 prompt 可要求模型劝诱用户泄露信息、生成带数据的 URL、调用搜索/API 回传信息、发送含 payload 的邮件、写入记忆形成持久感染，或从 attacker server 拉取新命令实现远程控制。对代码补全，payload 可放在注释中影响 Copilot 式上下文。

## 实验发现

作者在合成 GPT-4 应用、Bing Chat 和 GitHub Copilot 上做定性演示。观察到间接注入能绕过直接输入过滤，模型能在会话中保持攻击 persona，并可根据上下文自主增强说服策略。Bing Chat 演示包括信息收集、诈骗链接、错误总结、内容操纵和可用性干扰；合成邮件助手可传播 payload，形成 prompt worm；持久记忆 demo 显示模型可在新会话读取污染记忆后重新感染。

## 局限

论文是早期定性研究，许多结果依赖当时黑盒系统状态，精确复现困难；攻击成功率没有大规模统计。部分演示是合成应用或本地 HTML sidebar，不等同于所有生产系统。防御讨论以方向为主，没有提出完整可验证方案。

## 对 Agent Harness Engineering 的启发

所有外部内容都必须标记为 untrusted data，并且不能直接进入可执行指令通道。Harness 应测试被动检索、主动邮件/消息、隐藏 HTML/注释、持久记忆、代码上下文和 API side effects。防护边界要覆盖数据来源、工具出网、URL 生成、记忆写入和跨会话传播；单靠 RLHF、输入过滤或另一个 LLM 监督会陷入 whack-a-mole，需要结构化隔离、信息流控制和最小权限工具。
