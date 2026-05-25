# Reflexion: Language Agents with Verbal Reinforcement Learning

## 原 PDF 链接

https://arxiv.org/pdf/2303.11366

## 核心一句话

Reflexion 不更新模型权重，而是把环境反馈、测试失败或自评结果转成自然语言反思，写入 episodic memory，让 agent 在后续 trial 中用“语言经验”改进行动、推理和编程。

## 解决的问题/系统目标

LLM agent 已能与游戏、编译器、API 等外部环境交互，但传统强化学习需要大量样本和昂贵微调，不适合快速从少量失败中学习。Reflexion 的目标是在推理时实现 trial-and-error learning：失败后总结原因，下次尝试时把总结作为上下文使用。

论文覆盖三类任务：ALFWorld 多步决策、HotPotQA 推理/检索、HumanEval/MBPP/LeetcodeHard 编程。共同目标是让 agent 在少量尝试中利用反馈改善策略。

## 核心思想

Reflexion 把强化信号语言化。环境只给 binary reward、scalar score、编译错误或测试结果时，agent 很难直接知道哪里错了；Self-Reflection model 会读取轨迹和反馈，生成“我为什么失败、下次应怎么做”的文字经验。该经验进入长期记忆，下一轮 Actor 在短期轨迹和长期反思共同条件下行动。

这相当于用自然语言做 policy optimization：策略参数不是权重，而是底层 LLM 参数加 memory。反思文本提供可解释、可审计的语义梯度。

## 方法/架构/算法精华

Reflexion 包含三个模型角色。Actor 生成文本和动作，可基于 CoT 或 ReAct。Evaluator 评价 Actor 输出，可是环境 reward、heuristic、exact match、LLM evaluator、编译器或测试执行。Self-Reflection model 把 trajectory 和 reward 转成 verbal reinforcement cue。

记忆分为短期和长期。短期记忆是当前 trial 的 trajectory history；长期记忆是过去 trial 的 reflection。为了适配上下文窗口，长期记忆通常限制为最近 1 到 3 条经验。

循环流程是：Actor 执行生成 trajectory；Evaluator 判断成功或失败；Self-Reflection 生成反思；反思追加到 memory；环境重置并进入下一 trial；直到通过或达到最大尝试次数。编程任务中，系统还让模型生成 unit tests，过滤为语法有效测试，再用测试结果驱动反思。

## 实验与发现

ALFWorld 中，ReAct + Reflexion 用简单 heuristic 检测幻觉和低效规划，最终完成 130/134 个任务，比 ReAct-only 明显更强。失败分析显示，baseline 常误以为已经拿到某物品并继续执行长轨迹；Reflexion 能把长失败轨迹压缩成未来可用的 self-hint。

HotPotQA 中，Reflexion 在 CoT、CoT with ground-truth context 和 ReAct 检索设置下都提升表现。CoT(GT) baseline 仍有 39% 问题无法正确推理，Reflexion 使其准确率提升 14%。加入 episodic memory 也有帮助，但自反思比单纯放最近轨迹再多带来约 8% 绝对提升。

编程任务中，Reflexion 在 HumanEval Python 达到 91.0% pass@1，高于 GPT-4 baseline 80.1%；HumanEval Rust 从 60.0% 到 68.0%；MBPP Rust 从 70.9% 到 75.4%；Leetcode Hard Python 从 7.5% 到 15.0%。但 MBPP Python 从 80.1% 降到 77.1%，原因是自生成测试存在较高 false positive，错误实现通过内部测试后会被过早提交。

消融显示，测试生成和反思缺一不可。在 HumanEval Rust 50 个难题上，只有测试没有反思不能超过 baseline；只有反思没有测试甚至更差。环境反馈提供定位信号，语言反思负责把定位信号变成可操作修复计划。

## 局限/适用边界

Reflexion 仍可能陷入局部最优。如果任务需要高度多样化探索，而失败反思不能提出新的搜索方向，性能不会改善。WebShop 实验中，ReAct + Reflexion 未显著优于 ReAct，因为电商搜索需要更强的查询多样性和探索。

长期记忆只是滑动窗口，未使用更复杂的向量库、数据库或结构化经验管理。编程场景依赖测试质量，对于非确定函数、外部 API、硬件相关行为、并发或难以指定输入输出的函数，TDD 式反馈不稳定。较弱模型也不一定具备有效自我纠错能力，starchat-beta 上 Reflexion 没有提升。

## 对 Agent Harness Engineering 的启发

Reflexion 是 feedback loop harness 的基础模式：每次失败都应被压缩成可复用经验，而不是只把错误日志塞进下一轮 prompt。Harness 应明确区分 Actor、Evaluator、Reflection 和 Memory，并把反思作为可审计 artifact 保存。

环境接口的质量决定反思质量。编译器错误、测试输出、任务完成标志、heuristic loop detector、LLM evaluator 都可以成为反馈源，但必须尽量减少 false positive。尤其在 coding agent 中，内部测试通过不应直接等于任务完成，还需要隐藏测试、规范检查或外部 verifier。

对 Agent Harness Engineering 来说，Reflexion 提供了轻量级在线学习机制：不训练模型，只更新运行记忆。适合长任务、可重试任务和有明确反馈的环境；不适合反馈稀疏、搜索空间巨大且需要创造性探索的任务，除非配合更强的探索和记忆检索策略。
