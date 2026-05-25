# Synthetic Sandbox for Training Machine Learning Engineering Agents

- 原 PDF 链接：`papers/E_Execution_Sandbox/251_synthetic_sandbox_for_training_machine_learning_engineering_agents.pdf`
- 核心一句话：SandMLE 通过生成微型但可验证的合成 MLE 任务，把原本数分钟级的 ML pipeline 反馈压到十几秒，使 MLE agent 的轨迹级 on-policy RL 变得可行。

## 解决的问题

机器学习工程任务比 SWE 更难用 RL 训练：SWE 的验证通常是快速单元测试，而 MLE 每步可能要预处理数据、训练模型、跑推理、算指标，真实 Kaggle 风格任务平均执行约 200 秒。这样 GRPO 等 on-policy trajectory RL 的 rollout 成本过高，现有方法多退回 SFT 或离线 proxy reward，牺牲探索和泛化。

## 核心思想

作者指出 MLE 延迟主要来自数据规模，而不是执行逻辑本身。因此不要简单下采样真实任务并破坏 leaderboard 语义，而是从少量真实 seed 中抽取“结构 DNA”，程序化生成新的微型 MLE sandbox：每任务只有 50-200 条训练样本，但保留模态、特征、隐藏数学规则、噪声、评测指标和基线难度层级。

## 方法/系统/算法精华

SandMLE 是多 agent 环境工厂。Data Strategist 从 seed task 提取任务 DNA，迁移到新领域并注入噪声与隐藏规则；MLE Developer 写自包含 Python 脚本生成训练/隐藏测试数据、实现规则、跑多个 baseline 并锁定 milestone 阈值；MLOps Engineer 写 evaluator，硬编码指标、方向和阈值，对 submission 与隐藏标签对齐评分；Technical Writer 生成最终 Markdown 任务说明、数据格式和提交格式。环境通过 sanity check 保证阈值单调、dummy submission 低于关键阈值。训练时用 ReAct 多轮交互和 GRPO，reward 由格式、有效 submission、above median/bronze/silver/gold 等 milestone 组成，并只对 agent action/reasoning token 反传。

## 实验与发现

60 个 MLE-bench seed 生成 848 个训练任务、64 个验证任务，覆盖医疗、零售、制造、IT，模态包括图像 48.7%、表格 24.8%、文本、多模态、图、音频。合成任务可区分模型能力：Claude-4.5-Sonnet 胜率 92.9%，DeepSeek/Gemini/GPT-4o-mini 依次较低。执行时间从真实 seed 的 196.17s 降到 14.31s，快 13.7 倍。在 MLE-bench-lite 上，Qwen3-8B/14B/30B 经 SandMLE 后 Any Medal 分别达到 22.7%、22.7%、27.3%，相对 SFT baseline 提升 20.3%-66.9%；30B SandMLE valid submission 达 100%。在 MLE-Dojo 上，Qwen3-30B-SandMLE + MLE-Agent HumanRank 38.56，高于 base 29.12。

## 局限/适用边界

合成任务能保留结构复杂度，但仍可能缺少真实 Kaggle 数据分布、脏数据、规模效应和真实业务语义。微型数据可能鼓励过拟合小样本策略；context overflow 仍限制 test-time scaling，超过约 30 turns 后性能回落。评测依赖生成的隐藏规则和 evaluator 质量，需严格过滤避免 reward 漏洞。

## 对 Agent Harness Engineering 的启发

当真实环境太慢时，关键是找出瓶颈维度并构造“保结构、降成本”的 synthetic sandbox。MLE harness 可以把大数据任务拆成微型可执行 curriculum，用 milestone reward 缓解稀疏反馈。环境生成必须同时产出数据、隐藏答案、baseline 阈值、evaluator、样例 submission 和任务文档，并通过 sanity check 过滤，才能安全用于 RL。
