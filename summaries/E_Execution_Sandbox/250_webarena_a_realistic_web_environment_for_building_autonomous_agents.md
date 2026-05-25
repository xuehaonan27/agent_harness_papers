# WebArena: A Realistic Web Environment for Building Autonomous Agents

- 原 PDF 链接：`papers/E_Execution_Sandbox/250_webarena_a_realistic_web_environment_for_building_autonomous_agents.pdf`
- 核心一句话：WebArena 用可自托管、可重置的真实网站栈和功能正确性评测，把网页 agent 从静态/简化导航推进到长程、多站点、可执行的真实任务评估。

## 解决的问题

早期 web agent 环境常过度简化、依赖静态页面缓存、只覆盖单站点或用参考轨迹打分，无法衡量 agent 是否真正完成用户目标。真实网页又有 CAPTCHA、内容变动和配置漂移，难以公平复现。需要一个既真实又可控的 web 环境。

## 核心思想

WebArena 复刻常见互联网场景，但全部自托管在 Docker 中：电商、论坛、协作开发、内容管理系统，再加地图、计算器、scratchpad、Wikipedia 和文档知识库。任务用高层自然语言 intent 表达，评价不看 agent 走了哪条路径，而看最终网页/数据库/回答是否满足目标。

## 方法/系统/算法精华

环境形式化为状态、动作、观察和确定性转移。观察包括 URL、打开 tab、当前页面内容，可表示为 HTML DOM、截图或 accessibility tree；WebArena 首次强调多 tab web 任务，以贴近人类浏览习惯。动作空间包括 click、hover、type、press、scroll、tab_focus/new_tab/tab_close、go_back/go_forward、goto 和 `stop [answer]`，元素既可用坐标也可用 DOM/a11y 生成的 element id。状态由各网站数据库、登录用户、页面状态和跨站交互历史维护；任务输入是高层自然语言 intent，输出是最终网页状态/数据库变更或 stop answer。各网站由真实开源系统构建：Magento 电商、GitLab、Postmill Reddit-like forum、Magento admin CMS、OpenStreetMap/Wikipedia 等，并导入真实来源数据，如 95 个 subreddit、127,390 个 posts、661,781 个用户以及 Magento 商品数据。Docker 镜像内含代码、数据库和依赖，每个站点一个镜像，可通过停止并重建容器恢复初态。

## 实验与发现

benchmark 有 241 个模板、812 个实例，分为信息查询、站点导航、内容/配置操作，并包含不可达任务；模板变量让同一意图族能实例化到不同站点、用户角色、权限和数据对象。信息查询用 exact_match、must_include、GPT-4 fuzzy_match；导航和写操作用数据库查询、站点 API 或 JS locator 检查中间/最终状态，而不是比较参考轨迹。人类在 170 个抽样模板上成功率 78.24%，平均 110 秒。GPT-4 CoT 在带不可达提示时成功率 11.70%，去掉该提示后总成功率升至 14.41%；GPT-3.5 CoT 8.75%。不可达提示会让 GPT-4 把 54.9% 可行任务误判为不可行，说明指令设计会显著改变交互行为。运行配置中最大状态转移 30 步，重复同一动作超过三次或连续无效动作会提前停止，避免 agent 无限游走。

## 局限/适用边界

环境虽真实但仍是采样和复刻网站，不等同开放互联网；任务主要集中在四类网站和工具。部分 fuzzy evaluation 依赖 LLM 判断。Docker reset 对写任务有几秒到一分钟成本。基线以 accessibility tree 为主，未充分解决视觉网页 grounding。

## 对 Agent Harness Engineering 的启发

Web harness 应优先采用 self-hosted deterministic web stacks，而不是依赖 live services。评价应直接读取后端状态、页面状态和用户答案，支持多路径正确。多 tab、用户角色/权限、不可达任务、工具网站和知识库应作为默认能力。提示中的“无法完成就停止”会改变风险与成功率，harness 需要显式评估 premature stop、hallucinated success 和重复无效动作。
