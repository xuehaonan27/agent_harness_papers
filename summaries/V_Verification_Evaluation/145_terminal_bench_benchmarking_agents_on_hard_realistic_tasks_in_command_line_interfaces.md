# Terminal-Bench: Benchmarking Agents on Hard, Realistic Tasks in Command Line Interfaces

- 原 PDF 链接：[`papers/V_Verification_Evaluation/145_terminal_bench_benchmarking_agents_on_hard_realistic_tasks_in_command_line_interfaces.pdf`](../../papers/V_Verification_Evaluation/145_terminal_bench_benchmarking_agents_on_hard_realistic_tasks_in_command_line_interfaces.pdf)
- 核心一句话：Terminal-Bench 2.0 用 89 个真实工作流启发的容器化终端任务和最终状态测试，评估 frontier coding/CLI agents 在长程、硬任务上的自主完成能力，并把任务验证流程本身作为 benchmark 质量核心。

## 解决的问题/评测对象

论文评测对象是能在命令行环境中执行 shell、编辑文件、运行代码和调试系统的 agent。已有 benchmark 要么太容易、太短、偏静态软件修复，要么缺少真实终端工作流。Terminal-Bench 关注专业人员会做的高价值任务，例如配置遗留系统、复现研究、逆向二进制、构建内核或迁移数据库。

## 核心思想

每个任务是一个结果驱动的容器化挑战：给 agent 任务说明和 Docker 环境，agent 可以自由探索和修改，最终用隐藏测试检查容器状态是否满足目标。评分不看 agent 用了哪些命令，也不要求参考轨迹，只看最终状态是否通过测试。这保留了真实工作流的多路径性。

## 方法/指标/基准设计精华

一个 Terminal-Bench task 包含 instruction、Docker image、tests、human-written oracle solution 和 time limit。测试复制进容器后运行，检查最终状态。作者从 93 名贡献者的 229 个任务中筛出 89 个 Terminal-Bench 2.0 任务。

任务验证标准有三项：Specificity，说明和测试必须覆盖所有正确终态；Solvability，oracle solution 必须能通过测试；Integrity，不能让 agent 用真实部署中不存在的捷径作弊。审计流程包括提交清单、CI 和 LLM 检查、oracle 通过和 dummy solution 失败、专家人工 review、强模型试跑、人工轨迹审计、对抗 exploit agent、最终两名审计者确认。平均每个入选任务约 3 小时人工 review。

评测用 Harbor task format 和 Harbor harness，支持 Daytona 并行运行容器。指标以 resolution rate 为主，并分析成本、运行时间、模型调用次数、token 数、human-estimated difficulty 和 empirical difficulty。作者还构建了 trajectory-level failure taxonomy：Execution、Coherence、Verification；命令级失败另有 command-not-found、filesystem、runtime、REPL、invocation 等类别。

## 实验与发现

论文在 6 类 agent 和 16 个 frontier/open-weight 模型上至少重复 5 次，共 32,155 trials。Codex CLI + GPT-5.2 达到最高平均 resolution rate 63%，Terminus 2 + Claude Opus 4.5 为 58%，Terminus 2 + Gemini 3 Pro 为 57%。开放权重中 Kimi K2 Thinking + Terminus 2 约 36%。小模型约 15% 左右，部分任务没有任何模型解决。

模型选择通常比 agent scaffold 更关键：Codex CLI 从 GPT-5-Nano 换到 GPT-5.2 resolution rate 提升 52%；Gemini-2.5-Pro 从 OpenHands 换到 Terminus 2 提升 17%。成本跨度大，从每次 1 美元到 100 美元；多数尝试少于 20 分钟，但个别任务长达 2 小时、数百 API calls、接近 100M tokens。人类主观难度与 empirical difficulty 正相关 `r=0.436, p<0.001`，但大量人类认为 medium 的任务对模型是 hard。

失败分析中，GPT-5 judge 与 120 条人工标注轨迹对齐 90%（precision 92%，recall 90%）。命令级错误率从 Grok 4 的 9.2% 到 GPT-OSS-120B 的 26.7%；最常见命令失败是可执行文件不存在或不在 PATH，占 24.1%，其次是运行可执行文件失败 9.6%。

## 局限/适用边界

Benchmark 允许联网以贴近真实终端任务，这同时带来外部依赖漂移和潜在作弊风险。仓库中加入 canary 辅助去污染，但无法防止有意训练污染。任务由社区贡献，真实性和多样性提高了验证成本，也意味着少数任务可能仍不满足 specificity/solvability/integrity。测试最终状态可能漏掉不可接受的中间行为。human time estimate 是作者估计，不是真实人类基线。

## 对 Agent Harness Engineering 的启发

终端类 harness 应把任务包定义为 instruction、sandbox image、hidden tests、oracle solution、time limit，并默认只按最终状态打分。任务验证要像代码安全审计一样严肃：dummy baseline、oracle、LLM task checker、人类 review、对抗 exploit agent 都应纳入发布门槛。记录每条轨迹的命令级失败类别、成本、时间和 token，是把 leaderboard 转化为工程诊断系统的关键。
