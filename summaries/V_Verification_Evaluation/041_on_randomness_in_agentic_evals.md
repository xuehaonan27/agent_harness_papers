# On Randomness in Agentic Evals

## 原 PDF 链接

https://arxiv.org/pdf/2602.07150

## 核心一句话

Agentic eval 中单次运行的 pass@1 是高方差估计；即使 temperature=0，同一 agent 在 SWE-Bench-Verified 上也会出现足以淹没 2-3 个百分点改进的随机波动。

## 解决的问题/评测对象

论文评测 agentic coding 系统在 SWE-Bench-Verified 上的随机性，质疑当前论文和 leaderboard 常用的“每题只跑一次并报告 pass@1”的做法。

## 核心思想

Agent 不是一次文本生成，而是长时序的模型-工具-环境闭环。早期 token 或工具反馈的微小差异会通过自回归上下文放大成不同策略，因此需要多次独立运行和统计功效分析，不能把单点 pass@1 当稳定能力。

## 方法/指标/基准设计精华

- 基准：SWE-Bench-Verified，500 个任务。
- 配置：3 个模型（Qwen3-32B、DeepSWE-preview、Devstral-2）× 2 个 scaffold（nano-agent、R2E-Gym）× 默认温度和 temperature=0。
- 每个配置每题跑 10 次，共 60,000 条 agent trajectory、25.58B tokens、1.88M tool calls。
- 轨迹定义：每次运行是系统/用户 prompt、模型生成 token、工具调用和环境返回的完整线性序列；由于 scaffold 是 append-only，不做上下文压缩，适合定位 token 级分歧。
- 指标：单次 resolution rate `r_j`；多运行 pooled `pass@1`；`pass@k` 表示 k 次尝试至少一次成功的乐观边界；`pass^k` 表示 k 次尝试全部成功的一致性/悲观边界；first-token divergence 衡量两条轨迹第一次 token 分歧位置。
- 用 power analysis 估计检测给定效果量所需运行次数。

## 实验与发现

单次 pass@1 在 12 个配置中的范围跨度为 2.2-6.0 个百分点。例子：DeepSWE-preview + nano-agent 默认温度为 31.4% ± 1.0%，单次范围 28.8%-32.4%；Qwen3-32B + R2E-Gym 默认温度为 23.9% ± 1.4%，范围 21.4%-26.4%。temperature=0 仍不确定，例如 Qwen3-32B + R2E-Gym 为 22.3% ± 1.8%，DeepSWE-preview + nano-agent 为 20.4% ± 1.0%。轨迹通常在总长度前 1% 内分叉；DeepSWE-preview + nano-agent 默认温度中位分歧位置仅第 5 个 token，temperature=0 延后到第 56 个 token但不能消除分叉。`pass@5` 与 `pass^5` 最大差距达 24.9 个百分点；DeepSWE-preview + R2E-Gym 的 `pass@1` 为 34.4%，`pass@5` 到 52.9%，`pass^5` 只有 15.5%，说明成功强依赖随机探索。中位标准差 1.5% 时，检测 2% 改进约需每个 agent 9 次运行，检测 1% 改进约需 36 次。

## 局限/适用边界

实验集中在 SWE-Bench-Verified 和 append-only scaffold，未覆盖上下文压缩、记忆管理、多模态或真实生产环境的非确定性。10 次运行足以暴露问题，但对尾部方差和小效果量仍有限；多运行成本也显著增加。

## 对 Agent Harness Engineering 的启发

Agent leaderboard 应默认报告运行次数、方差、置信区间、`pass@k` 和 `pass^k`，并按预期效果量做 power analysis。对 1-3 个百分点的 harness 改进，必须多运行验证；否则可能只是抽到有利轨迹。日志层面还应记录 token 级分歧和工具调用分歧，用来定位方差来源。
