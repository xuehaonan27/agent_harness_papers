# The BrowserGym Ecosystem for Web Agent Research

**原 PDF 链接**：[papers/E_Execution_Sandbox/056_the_browsergym_ecosystem_for_web_agent_research.pdf](../../papers/E_Execution_Sandbox/056_the_browsergym_ecosystem_for_web_agent_research.pdf)

## 核心一句话

BrowserGym + AgentLab 把分裂的 web agent benchmarks 统一到同一 gym 接口、观察/动作空间和实验管理框架中，使跨 benchmark 评测、复现和轨迹分析成为标准流程。

## 解决的问题

Web agent 研究快速增长，但 MiniWoB、WebArena、WorkArena、VisualWebArena、WebLINX、AssistantBench 等 benchmark 代码、动作格式、环境重置和评测实践各不相同。研究者很难公平比较 agent、复现实验、复用已有实现或把新 benchmark 接入现有 agent。

## 核心思想

把浏览器任务抽象成 Gymnasium 环境：agent 每步接收统一观察，输出统一动作；benchmark 只负责 setup/validate/backend reset。再用 AgentLab 管理大规模并行实验、模型配置、日志、复现信息、leaderboard 和轨迹可视化。

## 方法/系统/算法精华

BrowserGym 基于 Chromium 和 Playwright。观察空间包括目标/聊天消息、打开 tabs、DOM、AXTree、截图、每个元素的 bid、bbox、visibility、Set-of-Marks 标记以及上一动作错误。动作空间底层可执行 Python/Playwright，但可通过 action_mapping 限制为高层 primitives，如 `click(bid)`、`fill`、`press`、`send_msg_to_user`、`report_infeasible`。任务扩展只需实现 setup 和 validate。AgentLab 提供 Study 对象、ray/joblib 并行、失败重跑、AgentXRay trace UI、动态 prompt 缩减、LLM/VLM API 封装、成本/token 追踪和 reproducibility journal。

## 实验与发现

论文将 6 类 benchmark 接入同一生态，并用 GenericAgent 比较 Claude-3.5-Sonnet、GPT-4o、GPT-4o Mini、o1 Mini、Llama-3.1 70B/405B。Claude-3.5-Sonnet 在多数 benchmark 最强：MiniWoB 69.8%、WorkArena L1 56.4%、WorkArena L2 39.1%、WebArena 36.2%；GPT-4o 在 VisualWebArena 上更强，为 26.7%。WorkArena L3 仍几乎未解，Claude 仅 0.4%。实验也显示统一接口能揭示模型差异、benchmark 偏差和 agent 失败模式，如导航错误、表单处理错误、任务理解错误、重复卡住、信息抽取失败和外部系统错误。

## 局限/适用边界

复现仍受 live website、地区语言、时区、浏览器/OS、API 模型静默更新、广告和随机任务影响。开放网页任务有安全风险和 robot detection 问题。WebArena/VisualWebArena 这类共享后端数据库任务容易发生 agent collision，限制并行度。同步交互循环也可能拖慢高频连续动作。

## 对 Agent Harness Engineering 的启发

Agent harness 应把环境接口、动作空间、安全限制和评测日志标准化，而不是为每个任务写一套胶水代码。bid、AXTree、截图、错误反馈和 chat channel 形成了实用的最小浏览器观察集；action_mapping 则是限制 agent 权限和稳定解析输出的关键层。大规模评测必须内建后端 reset、任务依赖、失败重跑、trace viewer 和复现 journal，否则结果很难可信。
