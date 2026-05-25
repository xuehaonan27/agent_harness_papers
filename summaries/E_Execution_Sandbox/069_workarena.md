# WorkArena: How Capable are Web Agents at Solving Common Knowledge Work Tasks?

**原 PDF 链接**：[papers/E_Execution_Sandbox/069_workarena_how_capable_are_web_agents_at_solving_common_knowledge_work_tasks_arxiv_preprint_arxi.pdf](../../papers/E_Execution_Sandbox/069_workarena_how_capable_are_web_agents_at_solving_common_knowledge_work_tasks_arxiv_preprint_arxi.pdf)

## 核心一句话

WorkArena 首次把 web agent 评测放到真实企业软件 ServiceNow 中，用 33 类原子知识工作任务暴露了当前 LLM agent 在复杂 UI、长上下文和非标准网页交互上的短板。

## 解决的问题

现有 web benchmark 多偏消费网站、玩具页面或通用网页浏览，缺少企业软件场景。企业 UI 往往动态、冗长、非标准、表单复杂、HTML/AXTree 巨大，但这些正是知识工作者日常使用的软件。作者希望评估 agent 能否完成菜单导航、填表、查知识库、下单、读 dashboard、列表过滤/排序等真实工作操作。

## 核心思想

以 ServiceNow Personal Developer Instance 为后端，构造可复现、可验证、可扩展的任务集合；每个任务由自然语言目标、setup/teardown、validator 和 oracle 组成，既能评测 agent，又能生成标准解轨迹。

## 方法/系统/算法精华

WorkArena 包含 33 个任务模板、19,912 个实例。任务类别包括 12 个列表过滤/排序任务、5 个表单创建任务、1 个知识库检索任务、9 个服务目录下单任务、4 个 dashboard 数值检索任务和 2 个菜单任务。每个任务实现 `setup()`、`teardown()`、`validate()` 和可选 `cheat()` oracle：setup 创建数据库条目、登录并导航到起始页；validate 通过数据库查询、URL/页面状态、列表条件或聊天答案给 0/1 reward；oracle 用 Playwright 自动完成任务，可用于生成参考轨迹。论文同时提出 BrowserGym：把浏览器建模为 POMDP，观察提供 chat、HTML DOM、AXTree、截图、bid、坐标、可见/可点击标记、上一动作错误；动作空间可在任意 Python、bid primitives 和坐标 primitives 之间切换。

## 实验与发现

作者用 chain-of-thought web agent 评测 GPT-4o、GPT-4o-V、GPT-3.5 和 Llama3，最大 15 步，主要用 AXTree 和 bid action，因为 ServiceNow 页面 HTML 可达 40k-500k token。WorkArena 整体成功率：GPT-4o 42.7%，GPT-4o-V 41.8%，GPT-3.5 6.1%，Llama3 17.9%。任务差异明显：GPT-4o 在知识库 80%、服务目录 77.8%、dashboard 62.5% 较好，但列表过滤任务全模型 0%，说明复杂非标准 widget 是硬瓶颈。对比 MiniWoB 与 WebArena，WorkArena 更能拉开强弱模型差距。消融显示 CoT 很关键；过多 prompt 特征会干扰弱模型；思考历史虽能记忆，但可能让 agent 固执于早期错误；视觉截图/SoM 在当时未显著提升。

## 局限/适用边界

WorkArena L1 多为原子任务，真实工作流的跨页组合、长程记忆和复杂决策不足，这也促成后续 WorkArena++。任务集中在 ServiceNow，平台特性可能影响泛化。部分任务最大 15 步限制对复杂任务偏紧。

## 对 Agent Harness Engineering 的启发

企业 agent 评测要接真实后端状态，而不是只看点击轨迹；validator 应直接检查数据库或业务对象是否正确。复杂 UI 需要多模态观察、元素 ID、错误反馈和高层动作原语共同支持。WorkArena 的 oracle/validator/task-template 设计适合作为 harness 的可扩展任务基座，再往上组合成业务流程任务。
