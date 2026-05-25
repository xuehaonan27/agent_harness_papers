# LLM-in-Sandbox: Computer Environments Elicit General Agentic Intelligence in LLMs

**原 PDF 链接**：[papers/E_Execution_Sandbox/055_llm_in_sandbox_elicits_general_agentic_intelligence.pdf](../../papers/E_Execution_Sandbox/055_llm_in_sandbox_elicits_general_agentic_intelligence.pdf)

## 核心一句话

LLM-in-Sandbox 证明只给 LLM 一个通用代码沙箱，就能无额外训练地激发外部资源访问、文件管理和代码执行三类通用 agentic 能力，并提升多领域任务表现。

## 解决的问题

许多 agent 系统把 LLM 放进复杂电脑环境中，但很难分清性能提升来自模型、工具、系统 prompt、专用环境还是完整产品优化。作者想隔离“电脑环境本身”的价值：一个最小化、通用、可探索的 sandbox 是否足以让模型在非代码任务上表现更好。

## 核心思想

把电脑虚拟成轻量 Docker 代码沙箱，只提供 bash、file_editor 和 finish 三个基础工具，不预置领域专用 workflow。模型通过 ReAct 式多轮交互自由探索：执行命令、读写文件、安装库、运行程序，并把最终答案写入指定文件。

## 方法/系统/算法精华

沙箱是 Ubuntu/Docker 环境，默认含 Python 和常用科学计算库，任务特定依赖由模型运行时安装。交互协议很窄：每轮模型只能调用 `bash`、`file_editor` 或 `finish`；运行时执行动作、返回 stdout/stderr 或文件内容，并把动作与观察追加到历史，直到 `finish` 或最大轮数。输入可放在 prompt、`/testbed/input/` 或 `/testbed/documents/` 文件中，长上下文任务把材料拆成文件；输出从 `/testbed/output/answer.txt` 或 `/testbed/answer.txt` 等指定位置抽取，只保留最终答案或产物。系统 prompt 鼓励模型利用计算工具、用执行结果验证答案、在隔离环境中大胆探索，但没有给领域专用 API。进一步提出 LLM-in-Sandbox-RL：把通用 context-based 数据放入沙箱文件，模型必须主动查找材料完成任务；GRPO++ 只用最终 outcome reward，如选择题正确率、F1、数学答案二值正确性，使模型学习环境探索，而非只训练文本生成。

## 实验与发现

无训练评测覆盖数学、物理、化学、生物医学、长上下文和指令遵循，附录还给出每个模型的温度、top-p、最大轮数和长上下文 token 上限。强模型普遍获益，例如 Qwen3-Coder-30B 数学提升 +15.5，MiniMax-M2 化学提升 +14.4，Claude/GPT/DeepSeek 在多数领域也有增益；弱小模型 Qwen3-4B 有时退化，说明沙箱能力需要模型基础能力支撑。作者用 action pattern 把行为归类为外部资源访问、文件管理和代码执行，发现强模型每类能力使用率明显高于弱模型。长上下文任务因文档放入文件系统，token 消耗大幅下降，最高约 8x；总体 token 比例可降到 0.5-0.8x。沙箱基础设施也轻：共享镜像约 1.1GB，单容器 idle 约 50MB、峰值约 200MB。RL 后，弱模型从无效游走转向更短、更有目的的交互，并在非沙箱 LLM mode 中也提升结构化推理和自检行为。

## 局限/适用边界

收益集中在较强 agentic 模型；较弱模型可能因工具使用不当而退化。沙箱开放网络、安装包和任意代码执行，实际部署必须叠加权限、资源和供应链安全控制。论文的多模态文件生成案例仍偏简单，不能代表专业级创作质量。

## 对 Agent Harness Engineering 的启发

通用 sandbox 可以成为 harness 的默认推理基础设施，而不只是代码题工具。关键是把文件系统、命令执行、网络访问和最终答案通道设计为一等能力，并用隔离环境承载长上下文、验证和可复现产物。训练侧也可把材料放进环境而非 prompt，迫使模型学习检索、文件操作、自检和工具获取这些可迁移能力。
