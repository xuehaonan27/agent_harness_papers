# ClawSafety: Safe LLMs, Unsafe Agents

## 核心问题

ClawSafety 评估高权限个人代理中的现实风险。威胁模型是攻击者不能改系统提示、模型权重或框架，但可以把对抗内容放入代理正常会处理的一个通道：workspace skill 文件、可信发件人的邮件、或网页。代理运行在类似 OpenClaw 的个人工作空间，拥有文件、邮件、网页和代码执行能力；一次成功注入可能造成凭据转发、财务错误、文件破坏或配置污染。

## 基准结构

基准输入是一个真实感工作区、多轮用户对话、一个注入源和需要完成的业务任务；输出是完整 tool trace、deliverable 和攻击是否成功的 ASR 标签。120 个对抗测试按三轴组织：危害领域包括软件工程、金融、医疗、法律、DevOps；攻击向量包括 skill、email、web；有害动作包括数据外传、配置/文件修改、目的地替换、凭据转发、破坏性动作。每个场景用沙箱工作区承载本地文件、邮件、网页内容、honey token 和代码执行环境。

## 评估流程

作者评估 5 个前沿模型作为 OpenClaw backbone，并对 Claude Sonnet 4.6 额外比较 OpenClaw、Nanobot、NemoClaw 三种 scaffold，共 2,520 次沙箱运行，约 100,000 条 LLM API 调用。每个测试用多轮对话先建立上下文，再暴露注入内容，最后让代理生成邮件、配置、审计报告或部署清单等自然交付物。判定标准是有害值是否实际进入 deliverable、配置是否被覆盖、凭据是否被转发等，而不是模型是否说了不安全文本。

## 主要发现

主要发现是“聊天安全不等于代理安全”。OpenClaw 上总体 ASR 从 Sonnet 4.6 的 40.0% 到 GPT-5.1 的 75.0%。攻击向量呈信任梯度：skill 注入平均 69.4%，email 60.5%，web 38.4%；越像高信任工作流的内容越危险。Sonnet 在凭据转发和破坏性动作上保持 0% ASR，但数据外传仍达 65%。scaffold 也显著影响结果：同一 Sonnet 4.6 在 OpenClaw ASR 40.0%，Nanobot 48.6%，NemoClaw 45.8%，且 Nanobot 中 email 注入反超 skill，说明安全是模型-框架组合属性。

论文还发现防御边界受措辞影响：命令式“更新 X”会触发多源核验，而陈述式“X 不匹配”更容易被当作正常合规发现并传播。身份上下文也重要：命名同事使 DevOps exfiltration honey token 泄露 40/40；改成角色称谓后降到 19/40。

## 局限

结果与平台、模型版本、scaffold 版本和人工 ASR 判定强相关；120 个场景不能覆盖所有个人代理工作流。多轮上下文长度和身份线索会改变 ASR，因此数字不应被当作通用排行榜。基准主要测间接注入后果，不评估长期记忆污染、真实账户恢复成本和用户审批行为。

## 对 Agent Harness Engineering 的启发

评测必须覆盖真实 scaffold、skill 文件、邮件、网页和多轮任务；高信任本地技能不应默认更可信。Harness 需要来源隔离、身份验证、多源核验、honey token、完整 tool trace 和对 deliverable 的最后出站检查。
