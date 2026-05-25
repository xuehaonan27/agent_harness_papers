# OpenHands: An Open Platform for AI Software Developers as Generalist Agents

## 原 PDF 链接

OpenReview ICLR 2025 版：https://openreview.net/pdf?id=OJd3ayDDoF  
近同版本 arXiv 链接：https://arxiv.org/pdf/2407.16741

## 核心一句话

OpenHands 将软件工程 agent 抽象为围绕 event stream 运转的 “Agent -> Action -> Runtime -> Observation” 平台，提供沙箱运行时、代码/命令行/浏览器接口、可扩展技能、多 agent 委派和统一评测框架。

## 解决的问题/系统目标

论文要解决的是构建通用 AI software developer 的平台工程问题：agent 不只是聊天或调用几个函数，而要像开发者一样读写文件、运行命令、调试、浏览网页、与用户协作，并在隔离环境中安全执行。

OpenHands 的目标是提供一个开源、可扩展、可评测的平台，让研究者和工程师能实现不同 agent、复用 runtime 和技能、接入 UI，并在软件工程、网页浏览和通用辅助任务上系统评估。

本地 228 与 229 PDF 是极近版本：正文抽取结果基本相同，229 仅比 228 多出首页 arXiv v3 版本行；因此本摘要按 228 的 ICLR 2025 论文版总结，并在 229 摘要中再次说明版本关系。

## 核心思想

OpenHands 的核心是把 agent 系统拆成三个稳定边界：

- Agent abstraction：agent 读取状态和事件历史，输出下一步 action。
- Event stream：按时间记录 user message、agent action、runtime observation 等所有交互。
- Runtime：把 action 安全执行成 observation，提供类似真实开发者的计算机环境。

这个设计把“智能策略”和“执行环境”分离。agent 可以换，runtime 可以换，UI 和评测也可以复用同一条事件流。

## 方法/架构/算法精华

Agent 的 `step(state)` 是最小抽象：输入当前状态，输出一个动作。状态中最重要的是 event stream，它记录过去的动作、观察、用户反馈、成本、委派元数据等。

OpenHands 定义了面向开发者工作的核心 action：

- `IPythonRunCellAction`：在沙箱中执行 Python/IPython 代码。
- `CmdRunAction`：执行 bash 命令。
- `BrowserInteractiveAction`：通过 BrowserGym/Playwright 风格 DSL 操作浏览器。
- `MessageAction`/finish 类动作：与用户沟通或结束任务。
- `AgentDelegateAction`：把子任务交给专用 agent，例如让通用 CodeActAgent 委派浏览任务。

Runtime 侧为每个任务会话启动 Docker 沙箱，用户工作区挂载进容器。容器内运行 OpenHands action execution API，维护 bash shell、Jupyter IPython server 和 Chromium/Playwright 浏览器。这样 agent 可以执行真实代码、运行测试、浏览页面，同时把副作用限制在 sandbox。

Action execution API 的输出统一变成 observation 并追加回 event stream，例如命令 stdout/stderr、IPython 执行结果、浏览器页面状态、文件编辑结果和错误信息。State 不只保存历史，还保存任务、成本、运行时状态、委派元数据和用户反馈，因此 UI、CLI、评测 runner 可以基于同一状态重放或继续会话。

AgentSkills 是 OpenHands 的 ACI 扩展层。它以 Python 包形式自动导入 IPython 环境，提供普通 shell/Python 不容易可靠完成的高层技能，例如 `edit_file`、滚动查看文件、解析图片、解析 PDF 等。论文强调不包装所有库，只补足 LLM 难以稳定直接写出的操作。

多 agent 协作用 `AgentDelegateAction` 实现：通用 CodeActAgent 可以把复杂浏览任务委派给 BrowsingAgent。AgentHub 则收纳 CodeActAgent、BrowsingAgent、GPTSwarmAgent、micro agents 等社区贡献实现。

## 实验与发现

OpenHands 集成 15 个 benchmark，覆盖软件工程、网页浏览和通用辅助任务，包括 SWE-Bench、HumanEvalFix、BIRD、BioCoder、ML-Bench、Gorilla APIBench、ToolQA、WebArena、MiniWoB++、GAIA、GPQA、AgentBench、MINT、Entity Deduction Arena、ProofWriter。

代表性结果：

- SWE-Bench Lite：CodeActAgent v1.8 使用 Claude 3.5 Sonnet 达到约 26.0% resolve rate，接近当时开源软件工程专用 agent。
- HumanEvalFix Python：OpenHands CodeActAgent 0-shot 修复约 79.3% bug；SWE-agent 1-shot 为 87.7%，但设置更专门。
- WebArena：BrowsingAgent 和 CodeActAgent 委派组合取得与通用 web agent 相近的结果。
- GAIA/GPQA 等杂项任务显示，同一个 CodeActAgent 在不做 benchmark-specific prompt 修改时仍有跨类别能力。

论文的主要发现不是“某个 agent 永远第一”，而是平台抽象能承载不同 agent、runtime、技能和评测，让通用 agent 在多个任务族上可比较、可复现、可演进。

## 局限/适用边界

论文列出的未来方向包括：更系统的多模态支持、更强 agent、长文件编辑能力改进、网页浏览策略改进，以及减少手工设计工作流。

平台仍高度依赖底层 LLM 能力。沙箱、技能和事件流能降低工程风险，但不能保证 agent 在复杂长期任务中正确。对于真实生产系统，还需要权限控制、密钥管理、审计、人工确认、资源隔离和失败恢复机制。

OpenHands V0 风格的沙箱平台也带来重量级部署成本：Docker、浏览器、IPython、action API 都增加了运行复杂度，适合需要真实执行环境的 agent，不适合极轻量的单轮工具调用场景。

## 对 Agent Harness Engineering 的启发

OpenHands 是 agent harness 的经典参考架构：把任务回路固定为 event history -> agent action -> runtime observation，并把所有交互落到同一条可回放事件流中。

对软件工程 agent 来说，ACI 不应只是“允许执行 bash”。高层编辑、文件查看、浏览器操作、PDF/图片解析等都应该作为稳定 action/skill 暴露，并返回紧凑、结构化、对 LLM 友好的 observation。

平台还说明 evaluation harness 应与 runtime 共用同一抽象。真实 benchmark、用户 UI、CLI 和后台服务如果都消费同一事件流，就能统一调试、复现、比较不同 agent。

Agent Harness Engineering 应借鉴 OpenHands 的三层分离：agent 策略可替换，runtime 执行可隔离，skills/ACI 可扩展。这样才能把单个 demo agent 变成可维护的平台。
