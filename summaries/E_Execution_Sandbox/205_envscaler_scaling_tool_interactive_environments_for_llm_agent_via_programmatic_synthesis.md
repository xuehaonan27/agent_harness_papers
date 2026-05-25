# EnvScaler: Scaling Tool-Interactive Environments for LLM Agent via Programmatic Synthesis

- 原 PDF 链接：`papers/E_Execution_Sandbox/205_envscaler_scaling_tool_interactive_environments_for_llm_agent_via_programmatic_synthesis.pdf`
- 核心一句话：EnvScaler 用程序化合成而不是人工手写或纯 LLM 模拟，批量生成带状态、规则、工具和可验证任务的交互环境，用于训练多轮工具型 agent。

## 解决的问题

训练会用工具的 LLM agent 需要大量可交互环境。真实系统访问受限且不稳定，纯 LLM 模拟容易幻觉和前后不一致，人工构建 sandbox 又覆盖面小、扩展慢。已有方法常只生成静态工具调用样本，缺少真实状态变化和基于最终状态的验证，无法支持 agent 自探索和 RL。

## 核心思想

作者把环境拆成可执行程序、环境文档和工具接口三部分，用 LLM 充当“环境程序员”，生成 Python 类来表示状态、规则和工具方法；再用另一个流程为每个环境生成初始状态、任务和终态检查函数。运行时可看作 POMDP：agent 看不到完整内部状态，只看到环境文档、工具 schema、任务和工具返回值；每个 tool call 读取或修改 Python 对象状态并返回结构化结果。关键不是让 LLM 在线扮演环境，而是让它离线写出可运行、可测试、能保持持久状态的环境程序。

## 方法/系统/算法精华

EnvScaler 包含 SkelBuilder 和 ScenGenerator。SkelBuilder 先从 API-Bank、ToolACE 等任务集中筛出“领域特定、持久状态、可读写”的任务，反推环境主题并去重；再规划 state schema、约束规则和工具操作，生成 Python class 属性和方法。每个工具方法都要求声明输入、输出、约束、错误边界，并在成功写操作时返回 success/message。最后用 frontend testing agent 只通过工具接口随机调用，backend checking agent 对比调用前后 state diff、源码逻辑和返回值，100 轮通过率低于 0.85 的环境被丢弃。ScenGenerator 为保留环境生成 JSON 初始数据库、贴合当前状态的挑战任务，并把任务拆成 checklist，再为每项生成 `check_func(final_state)` 终态验证函数，reward 是 checklist 通过比例，因此解法路径不固定。

## 实验与发现

最终从 266 个候选中过滤得到 191 个环境、约 7K 场景，平均每环境约 18.6 个工具、21.4 类状态。训练分非对话和对话两种设置：非对话时 agent 直接用工具完成任务；对话时还可向用户询问信息，环境反馈和用户回复共同构成历史。用这些环境训练 Qwen3 系列，在 BFCL-v3 Multi-Turn、Tau-Bench、ACEBench-Agent 上明显提升。SFT 平均提升 BFCL-MT 8.67 分、Tau-Bench 4.29 分、ACEBench 11.57 分；SFT 后再 RL 对 8B 等模型继续有增益。环境数量扩展带来持续收益，最相似和最不相似训练环境都能提升测试表现，说明学到的是可迁移的工具使用模式，而非记忆特定环境。

## 局限/适用边界

环境虽是程序执行，但仍由 LLM 合成，可能带有业务规则偏差、状态定义偏差和任务设计偏差。它主要覆盖文本型、领域特定、持久状态环境，不擅长开放网页搜索、动态异步系统、网络波动、接口延迟、多模态工具。当前规模约 200 环境、7K 场景，受实验资源限制。

## 对 Agent Harness Engineering 的启发

环境扩展应从“任务样本扩展”升级为“可执行世界扩展”。Harness 可以采用同样三件套：stateful program、tool schema、terminal-state verifier。合成环境必须经过自动 fuzz/dual-agent 审计，并以最终状态而非固定轨迹评分。对训练系统来说，应同时提供非对话任务和用户交互任务，让模型学习信息完整与信息缺失两种工作流。
