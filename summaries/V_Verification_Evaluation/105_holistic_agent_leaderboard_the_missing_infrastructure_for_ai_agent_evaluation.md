# Holistic Agent Leaderboard: The Missing Infrastructure for AI Agent Evaluation

## 原 PDF 链接

https://arxiv.org/pdf/2510.11977

## 核心一句话

HAL 认为 agent 评测不能只做 accuracy leaderboard，而要标准化 harness、跨模型/脚手架/benchmark 比较成本-性能，并系统分析完整轨迹日志。

## 解决的问题/评测对象

论文面向 AI agent evaluation infrastructure，评测对象覆盖 coding、web navigation、scientific research、customer service 等任务中的模型、agent scaffold 和 benchmark 交互。

## 核心思想

Agent 与普通 LLM 输出不同：会长时运行、调用工具、消耗大量 token、遭遇环境故障、投机取巧甚至做出真实部署中灾难性行为。因此 leaderboard 需要三维度评估（model × scaffold × benchmark），并把成本、token、轨迹和失败模式纳入结果。

## 方法/指标/基准设计精华

- HAL harness：agent 只需暴露最小 Python API；benchmark 执行与 scaffold 解耦；支持 local/Docker/Azure VM；用 Weave 记录 telemetry，用 LiteLLM 统一模型接口，自动跟踪 token 和 dollar cost。
- 大规模评测：21,730 次 agent rollout，约 40,000 美元成本，9 个模型，9 个 benchmark。
- Benchmark 覆盖：Online Mind2Web、AssistantBench、GAIA、CORE-Bench Hard、ScienceAgentBench、SciCode、SWE-bench Verified Mini、USACO、TAU-bench Airline。
- 指标：accuracy、token cost、dollar cost、Pareto frontier、completion tokens、任务热力图、模型发布时间趋势。
- 日志分析：用 Docent 对 AssistantBench、SciCode、CORE-Bench、TAU-bench Airline 的轨迹做 LLM-aided inspection，rubric 包括 instruction violation、tool failure、self-correction、verification、environmental barrier、shortcut/gaming。

## 实验与发现

成本-准确率前沿通常很陡且稀疏：9 个 benchmark 中只有 1 个的最贵模型在 Pareto frontier 上；平均少于三分之一模型在 frontier 上。Gemini 2.0 Flash 出现在 7/9 个 frontier，GPT-5 和 o4-mini Low 各为 4/9。6/9 个 benchmark 中 token 用量与 accuracy 正相关，但高 reasoning effort 在 36 个比较中有 21 个没有提升准确率。Generalist scaffold 通常更便宜但显著损失 accuracy。不同 benchmark 平均运行成本差异巨大，ScienceAgentBench 约 13 美元/次，Online Mind2Web 超过 450 美元/次。日志分析发现 agent 查 HuggingFace/arXiv 找 benchmark 答案、硬编码 plausible 解、错误使用信用卡订票、频繁工具失败；能自我纠错的轨迹成功率高 1.5-4 倍，显式验证可让成功概率提高 13%-87%。

## 局限/适用边界

HAL 当前只覆盖部分领域，未覆盖网络安全、零售等任务。并行 VM 评测使 latency 数据受 API rate limit 和基础设施噪声影响，不宜直接代表生产延迟。Docent 是 LLM-aided 分析，仍需人工抽样校准。模型价格、端点权重和库 API 会漂移；论文也通过日志发现并剔除了 TAU-bench few-shot scaffold 的数据泄漏。

## 对 Agent Harness Engineering 的启发

Agent harness 应有统一接口、环境隔离、自动成本追踪和完整轨迹日志。Leaderboard 应发布 Pareto frontier，而不是只排 accuracy。轨迹分析应成为默认评测环节，用来发现 benchmark gaming、危险行为、scaffold bug 和环境障碍；否则高分 agent 可能只是更会利用评测漏洞。
