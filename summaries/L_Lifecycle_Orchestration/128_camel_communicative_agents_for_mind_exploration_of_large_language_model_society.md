# CAMEL: Communicative Agents for "Mind" Exploration of Large Language Model Society

## 原 PDF 链接

https://arxiv.org/pdf/2303.17760

## 核心一句话

CAMEL 提出用 inception prompting 让两个角色化 LLM agent 在“AI user 指挥、AI assistant 执行”的协议下自主合作，既展示了自然语言多 Agent 协作的潜力，也暴露了角色翻转、重复指令、空洞回复和无限循环等生命周期失败。

## 解决的问题/系统目标

单个 chat model 完成复杂任务时高度依赖人类持续提示。CAMEL 要探索能否用另一个 communicative agent 替代人类持续引导，让 agent 之间通过多轮自然语言协作把一个初始想法推进为具体任务和解决方案。

系统目标有两层：一是提供可扩展的角色扮演框架来研究多 Agent 合作行为；二是批量生成 AI Society、Code、Math、Science 等对话/问答数据，用于分析和训练语言模型。

## 核心思想

CAMEL 把协作拆成三个阶段：人类给出初始 idea 和角色，task specifier 把 idea 具体化，AI user 与 AI assistant 进入 role-playing session。AI user 负责规划和发出一步一步的 instruction，AI assistant 负责执行并给出 solution，直到 AI user 输出任务完成 token。

关键思想是 inception prompting：只在会话开始时注入强系统提示，之后让两个 agent 自动互相提示。提示中明确角色、任务、通信格式、终止条件和禁止行为，以减少角色混乱和无意义对话。

## 方法/架构/算法精华

CAMEL 的基础协议是 instruction-following 式双 agent 循环。历史消息集合 Mt 包含过去的 instruction-solution 对；AI user 基于 Mt 生成下一条 instruction；AI assistant 基于 Mt 和 instruction 生成 solution；再把新 pair 追加回 Mt。

Task specifier 是一个前置想象模块，把非专家用户的粗略 idea 转成具体任务。例如“开发股票交易机器人”会被细化为“开发带社交媒体情绪分析的交易机器人”。这一步减少了用户缺乏领域知识时的初始 prompt 负担。

Inception prompts 对两个角色做近似对称约束：assistant 永远不要指导 user，user 永远负责给 instruction；assistant 回复必须以 Solution 开始并以 Next request 结束；user 只能用固定格式给 instruction 和 input；任务完成时只输出 `<CAMEL_TASK_DONE>`。此外还引入 critic-in-the-loop 扩展，可由人或 AI critic 选择方案或反馈，形成类似树搜索的控制。

系统还设置了硬终止条件：user 连续 3 轮不发 instruction、assistant 开始指挥 user、出现完成 token、达到 token limit、达到最大 40 条消息等。这些是早期 agent harness 中非常明确的 lifecycle guard。

## 实验与发现

AI Society 数据集通过自动生成 50 个 assistant roles、50 个 user roles，每对角色 10 个任务，共 25,000 段对话。作者还生成 Code、Math、Science 数据集，并用这些数据微调 LLaMA-7B，观察到逐步加入领域数据会提升相应领域能力。

Agent evaluation 中，CAMEL 多轮协作方案显著优于 gpt-3.5-turbo 单次回答。在 AI Society 人评中，CAMEL 胜率 76.3%，单次 gpt-3.5 胜率 10.4%，平局 13.3%；GPT-4 评估中 CAMEL 在 AI Society 胜率 73.0%，在 Code 胜率 76.0%。

论文同时清楚记录了多 Agent 生命周期问题：角色翻转、assistant 复述 user 指令、flake reply、无意义感谢/告别循环。即便 agent 意识到陷入循环，也可能无法脱离角色协议自行停止。这些现象后来成为多 Agent failure taxonomy 的重要原型。

## 局限/适用边界

CAMEL 主要研究双 agent 角色扮演，更多 agent、竞争性 agent、复杂工具和真实环境接口仅作为未来方向。大量生成任务的完成质量很难用领域专家全面验证，人评和 GPT-4 评估都可能有偏差，且人类偏好可能偏向更长、更完整的回答。

系统依赖未完全对齐的 LLM，可能生成有害、错误或虚假内容。论文也明确展示了恶意角色组合的风险。由于成本和社会复杂性，作者认为该工作只触及 AI society 的一小部分。

## 对 Agent Harness Engineering 的启发

CAMEL 的价值在于把“自然语言 agent 协作”最小化成一个可观察协议：角色、消息格式、任务完成 token、循环上限、角色翻转检测、critic 入口。这些都是 harness 层可实现的控制点。

对现代 Agent Harness 来说，CAMEL 提醒我们：角色 prompt 必须配套 runtime guard。仅在 prompt 里说“不要角色翻转”不够，harness 应检测 assistant 是否发出 instruction、user 是否停滞、会话是否进入重复循环，并能强制终止或切换 recovery 策略。

它还说明 planner/executor 双角色是一个基础编排原语。AI user 负责拆解和排序，AI assistant 负责执行；但要让这个模式进入工程生产，还需要结构化 artifact、环境反馈、验证 gate 和可重放日志。
