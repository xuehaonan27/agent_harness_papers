# OpenHands: An Open Platform for AI Software Developers as Generalist Agents

## 原 PDF 链接

https://arxiv.org/pdf/2407.16741

## 核心一句话

OpenHands 是一个面向软件开发者 agent 的开源平台：用事件流统一 agent、用户界面和沙箱运行时，用代码/终端/浏览器 action 让 agent 以接近人类开发者的方式完成软件工程与网页任务。

## 解决的问题/系统目标

论文关注的是从“能写代码的模型”到“能执行软件开发工作流的 agent 平台”的差距。现实软件任务要求 agent 能检查仓库、编辑文件、运行测试、调试报错、联网查资料、与用户多轮协作，并且不能破坏用户机器。

OpenHands 的目标是给这些能力提供统一工程底座：简单 agent 抽象、安全 runtime、可扩展 ACI/skills、多 agent 委派、AgentHub 和横跨 15 个 benchmark 的评测框架。

本地 229 PDF 为 arXiv:2407.16741v3，生成时间晚于 228；与 228 的正文抽取结果几乎完全一致，仅多出首页 arXiv 版本行。因此 228 和 229 可视为同一篇的极近版本/发布形态差异，而非两篇独立工作。

## 核心思想

OpenHands 把 agent 系统定义成事件驱动的软件平台，而不是单个 prompt：

- State 保存任务执行相关信息，尤其是按时间排列的 event stream。
- Agent 查看历史事件并产生 action。
- Runtime 执行 action 并返回 observation。
- UI、CLI、评测框架都围绕同一事件流观察和控制 agent。

这种架构把 agent 生命周期显式化：初始化、用户输入、动作生成、沙箱执行、观察反馈、委派、暂停/继续、最终提交都可以被记录和复现。

## 方法/架构/算法精华

OpenHands 的核心 action 面向软件开发环境：

- Python/IPython action 用于写脚本、快速实验、调用 Python 工具。
- Bash command action 用于运行测试、安装依赖、执行系统命令。
- Browser action 用于网页导航、点击、填写表单、读取可访问性树和页面状态。
- Message/finish 类 action 用于询问用户、报告进展或结束任务；delegate action 用于把子任务交给另一个 agent。

Runtime 为每个任务启动隔离 Docker sandbox，并在其中运行 action execution API。该 API 持有 bash shell、Jupyter IPython server 和 Playwright Chromium 浏览器。用户工作区以挂载目录形式进入容器，使 agent 可以真实修改项目文件，但副作用被限制在沙箱内。

Action execution API 的输出统一变成 observation 并追加回 event stream，例如命令 stdout/stderr、IPython 执行结果、浏览器页面状态、文件编辑结果和错误信息。State 不只保存历史，还保存任务、成本、运行时状态、委派元数据和用户反馈，因此 UI、CLI、评测 runner 可以基于同一状态重放或继续会话。

AgentSkills 是论文对 ACI 的平台化实现。它不是把所有工具都枚举成函数，而是把 LLM 在软件任务中常失败的操作封装为 Python utilities，例如基于行号的编辑、文件滚动查看、图片/PDF 解析等，并自动注入 IPython 环境。

多 agent 委派通过 `AgentDelegateAction` 实现。通用 agent 可以把浏览等子任务交给专用 agent；micro agent 则允许社区以较低成本贡献面向特定任务的 prompts 和行为配置。

## 实验与发现

OpenHands 的评测覆盖三大任务族：

- 软件工程：SWE-Bench、HumanEvalFix、BIRD、BioCoder、ML-Bench、Gorilla APIBench、ToolQA。
- 网页浏览：WebArena、MiniWoB++。
- 通用辅助：GAIA、GPQA、AgentBench、MINT、Entity Deduction Arena、ProofWriter。

结果显示，CodeActAgent 在 SWE-Bench Lite 上可达到约 26.0% resolve rate；HumanEvalFix Python 0-shot 约 79.3%；WebArena 上 BrowsingAgent/委派式 CodeActAgent 取得与通用 web agent 可比的成功率。GAIA、GPQA 等结果说明，同一平台 agent 能跨越代码、浏览、工具使用、推理和多模态辅助任务。

论文的重要实验价值在于：OpenHands 提供了可复用 evaluation harness，使不同 agent 在同一 runtime、同一任务接口和同一记录机制下比较，而不是每个 benchmark 都重写一套运行器。

## 局限/适用边界

OpenHands 仍面临典型长程 agent 问题：复杂任务成功率不稳定，长文件编辑容易失败，浏览任务需要更好的重试和自评估策略，多模态支持还不够系统。

它也带来平台运行复杂度：Docker 沙箱、浏览器、IPython server、REST action API 都是可故障组件。对于轻量工具调用，OpenHands 可能偏重；对于真实软件工程任务，这些组件则是必要的安全和可观察性成本。

论文版本属于平台论文，很多性能改进来自 agent、模型、prompt 和技能组合，而不是单一算法创新。因此适用边界应理解为“开放平台和 harness 设计参考”，不是保证任意 agent 自动强大的方法。

## 对 Agent Harness Engineering 的启发

OpenHands 说明 agent harness 的核心资产是事件流。只要 action、observation、user message、delegation 和评测结果都进入同一 log，系统就能支持回放、调试、UI 展示、成本统计和 benchmark 对齐。

对软件工程 agent，runtime 必须接近真实开发环境：文件系统、终端、解释器、浏览器和可配置依赖缺一不可。只给 JSON 工具列表，会限制 agent 处理开放式仓库任务的能力。

ACI 应以“减少 LLM 易错操作”为原则设计，而不是机械暴露底层 OS。文件编辑、搜索、滚动、浏览器动作、解析文档等都应返回短而信息密度高的 observation。

可组合 harness 可以采用 OpenHands 的形状：通用 CodeAct loop 做主干，专用 agent/skills 作为委派模块，benchmark runner 作为外部生命周期控制器。这种设计比单 agent 脚本更容易演进到生产系统。
