# AgentBench: Evaluating LLMs as Agents

- 原 PDF 链接：[`papers/V_Verification_Evaluation/134_agentbench_evaluating_llms_as_agents.pdf`](../../papers/V_Verification_Evaluation/134_agentbench_evaluating_llms_as_agents.pdf)
- 核心一句话：AgentBench 把 LLM-as-Agent 评测扩展到 8 类交互环境，用统一 harness、环境隔离和加权总分揭示了商业闭源模型与 70B 以下开源模型之间的明显 agent 能力差距。

## 解决的问题/评测对象

论文评测对象是文本 LLM 作为 autonomous agent 在交互环境中的推理、决策、工具使用和指令遵循能力。传统静态 NLP benchmark 只看单轮答案，难以衡量 agent 在多轮环境反馈下是否能持续行动、修正错误并完成目标；早期 agent benchmark 又常局限于单一环境或封闭动作空间。AgentBench 试图提供一个多环境、可复现、可横向比较的 agent 评测套件。

## 核心思想

作者把 LLM-agent 交互形式化为 POMDP：agent 根据历史观察输出行动，环境返回新观察和终止状态。AgentBench 不要求统一动作语义，而是在每个环境中保留真实任务接口，同时用统一的模型服务、任务服务和评测客户端调度不同任务，以保证多环境评测可运行、可扩展、可隔离。

## 方法/指标/基准设计精华

8 个环境分为三类：代码 grounding 包括 Operating System、Database、Knowledge Graph；游戏 grounding 包括 Digital Card Game、Lateral Thinking Puzzle、House Holding；Web grounding 包括 Web Shopping、Web Browsing。指标不是单一 accuracy，而按环境定义：OS/DB/House Holding 用成功率，KG 用 F1，DCG 用 reward，LTP 用 game progress，Web Shopping 用 reward，Web Browsing 用 step success rate。

Dev/Test 共 269/1014 个任务，估计约 3k/11k 次模型调用。总分不是简单平均，而是用各任务跨模型平均分的倒数作为固定权重，降低 Web Shopping 这类高分任务支配总分的风险。执行结果还被归为 Completed、Context Limit Exceeded、Invalid Format、Invalid Action、Task Limit Exceeded，便于把失败区分为能力失败、格式失败、动作空间失败和上下文失败。

评测实现采用 server-client 架构：模型只需暴露 HTTP server；复杂环境封装为 Docker；任务拆成多个 worker 隔离运行。提示采用 Thought+Action 单轮输出格式，temperature=0；多轮历史超过约 3500 token 时做前文省略，并插入 omitted notice。

## 实验与发现

论文评测 29 个 API 和开源模型。GPT-4 总分 4.01，在 6/8 个环境领先；Claude-3 为 3.11，GLM-4 为 2.89，GPT-3.5-turbo 为 2.32。商业 API 模型平均总分 2.32，开源模型平均 0.51；70B 以下开源模型中 CodeLlama-34B-Instruct 最高，为 0.96，仍低于 GPT-3.5-turbo。

失败分析显示 Task Limit Exceeded 是主要失败来源，说明长程决策和自我终止判断弱。Database 和 Digital Card Game 中 Invalid Format 很突出，House Holding 与 Web Browsing 中 Invalid Action 较高，说明格式契约与动作空间约束是 agent harness 的一等评测对象。代码训练影响并不单向：CodeLlama 在程序化流程任务上有优势，但在游戏推理和 Linux 交互中不稳定。高质量对话对齐数据显著影响 agent 能力，Vicuna-13B 可接近更大的 CodeLlama-34B。

## 局限/适用边界

8 个环境覆盖广，但每类仍是少量任务族，不能代表所有真实工作流。总分权重依赖作者最初评测模型的平均表现，后续模型分布改变时可能引入历史偏置。Web 和外部知识任务存在数据漂移风险。上下文截断策略和固定 prompt 会影响多轮能力结论。部分环境来自已有 benchmark，可能存在训练污染。不同环境指标尺度不同，即便加权后，总分仍不等同于真实生产收益。

## 对 Agent Harness Engineering 的启发

Agent harness 不应只报告最终 success rate，还要把失败拆成格式、动作、上下文、超时、环境错误等可诊断类别。多环境总分需要明确权重来源，并保留分环境分数。Docker 环境隔离、HTTP 模型适配、可恢复调度和温度/截断策略记录是复现 agent 评测的基本设施。对于工程 harness，格式遵循和动作合法性本身就是能力指标，不能只在 parser 失败后丢弃样本。
