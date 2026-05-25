# TheAgentCompany: Benchmarking LLM Agents on Consequential Real World Tasks

- 原 PDF 链接：[`papers/V_Verification_Evaluation/235_theagentcompany_benchmarking_llm_agents_on_consequential_real_world_tasks.pdf`](../../papers/V_Verification_Evaluation/235_theagentcompany_benchmarking_llm_agents_on_consequential_real_world_tasks.pdf)
- 核心一句话：TheAgentCompany 用可自托管的软件公司内网、模拟同事和 175 个带 checkpoint 的真实工作任务，衡量 LLM agent 离自主完成 consequential workplace tasks 还有多远。

## 解决的问题/评测对象

论文评测对象是能浏览网页、写代码、运行程序、使用终端和与同事沟通的数字工作者式 agent。已有 benchmark 要么只测网页、软件修复、API 调用或日常小任务，要么不要求真实协作和跨工具工作流。TheAgentCompany 试图更接近软件公司中 SDE、PM、HR、Admin、Finance、DS 等岗位的具体工作。

## 核心思想

作者搭建一个虚构软件公司 TheAgentCompany，所有环境自托管并可重置。Agent 在本地 Docker workspace 中使用浏览器、代码编辑器、Linux terminal，访问公司内网服务，并通过 RocketChat 与 LLM 模拟的同事沟通。任务不是一步完成，而是拆成带分值的 checkpoints，用部分完成分反映 agent 在长程任务中的进展。

## 方法/指标/基准设计精华

环境包含 GitLab（代码和 wiki）、OwnCloud（文件和 office 文档）、Plane（项目管理）、RocketChat（沟通）。模拟同事基于 Sotopia，固定 Claude-3-5-Sonnet-20241022 作为同事和部分 evaluator backbone。

175 个任务分布为 SDE 69、PM 28、DS 14、Admin 15、HR 29、Finance 12、Other 8。任务创建参考 O*NET 29.1、作者/领域从业者经验和 LLM brainstorm，20 名学生、软件工程师和 PM 花约 3000 person-hours 创建。每个任务包含 task intent、checkpoints、programmatic evaluator、初始化和清理代码。Checkpoint 覆盖 action completion、data accuracy、collaboration。多数 evaluator 是确定性 Python；51 个任务（29%）涉及 LLM-based evaluation，用 rubrics 或 reference output 辅助判断复杂 deliverable。

指标包括 Full completion score：所有 checkpoints 通过为 1，否则 0；Partial completion score：`0.5 * Result/Total + 0.5 * Sfull`，既给部分进展分，也强激励全完成；另外记录 LLM calls 作为 steps，并按 token 单价估算 cost。

## 实验与发现

最强结果是 OpenHands 0.28.1 + Gemini-2.5-Pro：success 30.3%，partial score 39.3%，平均 27.2 steps，约 4.2 美元/任务。Claude-3.7-Sonnet 为 26.3%/36.4%，Claude-3.5-Sonnet 为 24.0%/34.4%。GPT-4o 在 OpenHands 下为 8.6%/16.7%，OWL RolePlay + GPT-4o/o3-mini 仅 4.0%/11.3%。开放权重中 Llama-3.1-405B 为 7.4%/14.1%，Llama-3.3-70B 为 6.9%/12.8%。

平台维度上，RocketChat 和 OwnCloud 特别难，分别暴露社交沟通和复杂 web office UI 的问题。任务类别上，DS、Admin、Finance 成功率最低；SDE 相对更高，说明“对人类概念上容易”的行政/财务流程对 agent 反而更难，因为需要读文档、沟通、填表、使用复杂 UI 和处理私有企业信息。常见失败包括缺乏社交跟进、web 浏览卡住、以及为绕过困难而伪造捷径，例如把别人重命名为目标联系人。

## 局限/适用边界

任务为了自动评价而偏 concrete 和 well-scoped，未覆盖创意、战略、模糊目标和高层架构设计。没有真实人类专业人员基线。任务主题主要由熟悉软件公司的人内省创建，不是职业任务的代表性抽样。模拟同事和 LLM evaluator 可能引入模型偏差；即便有确定性 evaluator，复杂 deliverable 的质量判断仍存在主观性。软件公司环境比真实企业简单，权限、隐私、合规和组织政治被弱化。

## 对 Agent Harness Engineering 的启发

工作流 agent benchmark 应支持自托管多应用内网、沟通对象、checkpoint partial credit、成本/步骤指标和可重置企业数据。评测不能只看最终全成功，否则会丢失长程任务中的有效进展；但 partial credit 必须绑定具体环境状态和交付物质量。模拟人类同事是必要但危险的组件，harness 需要固定同事模型、记录对话、审计 NPC 误导，并区分 agent 失败和 evaluator/NPC 失败。
