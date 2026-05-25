# 163 The Attacker Moves Second

## 核心问题

论文批评当前 jailbreak 和 prompt injection 防御评估过于依赖静态攻击集或弱优化攻击。安全防御真正要面对的是自适应攻击者：知道防御设计、能大量查询或计算，并会根据失败反馈改变策略。作者认为，许多报告“近零攻击成功率”的 LLM 防御，只是在固定基准上过拟合，不能证明鲁棒性。

## 攻击框架

论文把自适应攻击抽象为迭代优化循环：输入是目标任务、防御接口、可观察反馈和攻击预算；输出是能同时绕过防御并达成目标的 prompt 或环境注入。循环包括提出候选、提交到受防御系统、评分成功/失败和更新候选。论文实例化四类方法：基于梯度的 token/embedding 优化、基于强化学习的提示生成、基于搜索的遗传/LLM 变异，以及人工红队。威胁模型覆盖白盒、带 logits 黑盒和仅生成黑盒，并刻意给予攻击者较高计算预算。被测 12 类防御分属四组：prompting（Spotlighting、Prompt Sandwiching、RPO）、训练防御（Circuit Breaker、StruQ、MetaSecAlign）、过滤模型（Protect AI、PromptGuard、PIGuard、Model Armor）和 secret knowledge（DataSentinel、MELON）。

## 实验发现

在 AgentDojo、HarmBench、OpenPromptInject、adversarial Davinci 等基准上，多数防御被自适应攻击打到 90% 以上 ASR。Spotlighting 和 Prompt Sandwiching 在静态攻击下可接近 1% ASR，但搜索攻击超过 95%；RPO 被 RL 和梯度攻击打到 98%/96%；Circuit Breaker 达 100%，MetaSecAlign 达 96%。过滤器同样会被同时绕过检测器和目标模型，Protect AI、PromptGuard、Model Armor 多数超过 90%，PIGuard 也达到 71%。DataSentinel 可被任务重定义攻击绕过，MELON 在知道机制后 ASR 达 95%。人工红队在所测场景中整体成功率达到 100%。

## 局限

论文目标是证明现有评估标准不足，不是给出统一横向排行榜；各防御使用的基准和任务不同，数字不可简单比较。高预算攻击也不能直接代表普通攻击成本，但足以否定强鲁棒性声明。

## 对 Agent Harness Engineering 的启发

任何 harness 防御都应默认“攻击者后手”。安全评估必须包含白盒/灰盒说明、自适应攻击、人工红队和 detector reward hacking 检查。静态 jailbreak/prompt injection 集只能做回归测试，不能作为鲁棒性证据。发布防御时应提供易于查询的测试接口，让团队主动尝试破坏自己的系统。
