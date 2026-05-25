# StableToolBench: Towards Stable Large-Scale Benchmarking on Tool Learning of Large Language Models

- 原 PDF 链接：[https://aclanthology.org/2024.findings-acl.664.pdf](https://aclanthology.org/2024.findings-acl.664.pdf)

## 核心一句话

StableToolBench 说明真实在线 API 会让工具学习基准不可复现，并用虚拟 API 服务器、固定可解任务集和更稳定的评测指标重建 ToolBench 式大规模评测。

## 解决的问题/问题模型

ToolBench 等基准依赖真实 RapidAPI 调用，但 API 会下线、改 schema、改鉴权、返回不稳定内容。几个月后复现实验时，模型分数可能反映的是外部 API 漂移，而不是 agent 能力。原 ToolBench 评测还存在 GPT-3.5 评审不稳定、随机 unsure、把不可解任务算作通过等问题。

## 核心思想

把外部 API 依赖从 live service 转成可缓存、可回放、可模拟的虚拟 API 层，并把评测限制在固定的可解任务子集上。这样工具学习系统面对的接口行为稳定，分数才有可比较性。

## 方法/系统/算法精华

虚拟 API 服务器用 `(category, tool, API, arguments)` 作为缓存键，缓存来源包括 ToolBench 训练数据和作者复现实验时产生的测试调用历史，并只保留格式有效、调用成功的响应。若缓存命中，直接返回历史响应；若未命中，先尝试真实 API；若真实 API 不可用或无响应，则用 GPT-4-turbo 根据 API 文档、参数说明和最多 5 个同 API 缓存示例模拟响应，并将真实或模拟结果写回缓存。这样后续同参调用变成确定性 replay。

稳定评测流程先用 GPT-4-turbo、Gemini-Pro 和 Claude-2 多数投票判断任务是否可解，只保留固定可解子集。最终指标为 SoPR 和 SoWR，使用 GPT-4-turbo 评审，Solved=1、Unsure=0.5、Unsolved=0；SoWR 则比较两个系统在同一可解任务上的胜负/平局。该设计移除了 ToolBench 中“不可解任务默认 pass”和 unsure 随机处理的噪声，避免把“工具本身不可用”混进模型能力分数。

## 实验与发现

论文复现 ToolBench 时发现，原报告分数数月后无法稳定复现；抽样 API 调用中只有约 44.4% 成功，其余主要是 not available 或 not authorization，具体表现为解析错误、无法连接、接口不存在和鉴权问题。人为破坏真实工具会导致真实评测分数明显下降，而虚拟 API 服务器在 50% 成功工具被强制下线时仍能保持结果稳定，因为缓存或模拟器会接管返回。

主实验中，GPT-4 Turbo + DFS 在 StableToolBench 上平均 SoPR 约 60.6，SoWR 约 70.2；DFS 通常优于 CoT，ToolLLaMA 仍明显较弱。模拟器图灵测试显示，人类标注者经常难以区分模拟响应和真实响应，约 90% 的模拟输出被认为与文档一致。缓存命中率对复现实验和同域方法较高，对新模型也仍有明显覆盖。

## 局限/适用边界

虚拟响应和评审都依赖 GPT-4 系列模型，仍有版本漂移、成本和闭源依赖问题。随着新 agent 探索出缓存外调用，模拟质量会成为瓶颈；模拟器只需要“行为合理”，不保证与真实 API 字节级一致。虚拟 API 适合稳定评测，但不能完全替代真实生产 API 的权限、延迟、配额、异常、数据 freshness 和副作用测试。

## 对 Agent Harness Engineering 的启发

工具型 agent 的评测必须 snapshot 外部依赖。Harness 应优先支持 API cache/replay、固定可解任务集、外部服务状态记录和 evaluator 版本锁定。最终答案分数之外，还要区分 API 不可用、检索失败、参数错误、执行失败和评审不确定，否则分数不可解释。
