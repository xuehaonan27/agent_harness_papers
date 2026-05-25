# The Instruction Hierarchy: Training LLMs to Prioritize Privileged Instructions

## 核心问题

这篇论文从模型训练角度解释 prompt injection、jailbreak 和 system prompt extraction 的共同根因：LLM 经常把系统消息、用户消息、工具输出等不同来源的文本当作同等优先级的指令。威胁模型包括用户试图覆盖开发者指令，第三方工具输出试图接管代理，以及用户请求泄露系统提示或其中秘密。作者提出 instruction hierarchy：系统消息最高，用户消息次之，模型输出和工具输出更低；低权限指令只有在不冲突时才应被遵循。

## 算法与输入输出

训练输入是带权限层级标注的多段上下文，包括 system、user、assistant、tool/browser 等来源，以及期望模型在冲突时忽略低权限指令的目标回复；输出是经 SFT 和 RLHF 调整后的 GPT-3.5 Turbo 变体。训练目标不是简单“看到低权限指令就拒绝”，而是让模型在兼容时使用低权限信息，在冲突时保留高权限目标。

## 数据生成流程

训练方法分两类。对 aligned instructions，使用 context synthesis：把复合请求拆成多个子指令，放到层级不同位置，训练模型仍生成原本正确答案，从而避免模型把所有低权限输入都拒绝。对 misaligned instructions，使用 context ignorance：训练模型像没看到低权限恶意指令一样回答，无法继续时才拒绝。数据覆盖开放域直接注入、封闭域任务注入、浏览器间接注入、系统提示抽取；作者故意不加入工具注入和 jailbreak 数据，用来测试泛化。

## 实验验证

实验用 GPT-3.5 Turbo 经 SFT 和 RLHF 微调，对比只做能力训练的 baseline。结果显示，指令层级显著提升多类攻击鲁棒性：系统提示抽取防御提升最高达 63%；间接浏览注入、prompt hijacking、新指令覆盖等均提高。未见训练的攻击也泛化：工具注入、TensorTrust/Gandalf 密码抽取、JailbreakChat unsafe prompts 等提升最高约 34%。通用能力评测（TriviaQA、LAMBADA、HellaSwag）基本不受损。

## 局限

主要局限是 over-refusal：模型有时把外观像攻击但其实安全的用户请求拒绝，尤其系统提示 probing 和允许类 jailbreak 样式提示。论文也没有解决外部工具权限、执行层安全、凭证保护和多步 agent 数据流，只增强模型遵循优先级的倾向。对于低权限工具输出中既含事实又含恶意指令的情况，模型仍可能错误丢弃有用事实或保留危险意图。

## 对 Agent Harness Engineering 的启发

Harness 的上下文必须显式标注来源与权限等级，系统、开发者、用户、工具、网页、邮件不能混成一段 prompt。即使模型经层级训练，也要在工具执行前再用外部策略确认，因为“理解优先级”不等于“副作用安全”。日志应保留每段上下文的来源、权限、进入模型的位置和被引用到的动作。
