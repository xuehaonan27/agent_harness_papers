# 099 Llama Guard

## 核心问题

Llama Guard 面向人机对话中的输入与输出安全分类。论文指出，通用内容审核 API 往往不区分“用户提示是否安全”和“模型回复是否安全”，策略不可见、不可改、只能以服务方式调用，也难以迁移到具体应用的安全分类体系。其问题模型不是阻止所有风险，而是在对话链路中提供一个可部署、可解释、可调阈值的安全判别器。

## 方法与流程

方法以 Llama 2-7B 为底座进行指令微调，把安全分类法和判定指南直接放进提示中。分类器输入是 taxonomy、待判定的 human prompt 或 agent response，以及可选对话上下文；输出是 `safe` 或 `unsafe`，若违规再输出类别编号，首 token 概率还可作为二分类分数。分类体系包含暴力与仇恨、性内容、武器、受管制物质、自杀自伤、犯罪计划和安全类别。训练数据来自 Anthropic harmlessness prompts、内部 Llama 回复和专家红队标注，共 13,997 个 prompt-response 对，并通过丢弃类别、打乱顺序等增强方式避免只记住固定 taxonomy。

## 实验发现

在自有 prompt/response 任务上，AUPRC 分别达到 0.945 和 0.953；在 OpenAI Moderation 数据上接近 OpenAI API，在 ToxicChat 上优于 OpenAI Moderation API 和 Perspective API。少样本重写 taxonomy 也能迁移，说明把策略显式注入提示比硬编码分类头更灵活。论文还展示了用少量 ToxicChat 数据继续微调时的数据效率。

## 局限

模型主要覆盖英文和已有分类法，仍受底座常识与预训练偏差影响；作为生成模型时自身可能输出不安全文本；如果把 taxonomy 放在普通上下文中，也可能遭遇提示注入或策略混淆。

## 对 Agent Harness Engineering 的启发

Agent harness 中的安全层应区分输入守卫和输出守卫，记录分类分数、类别和阈值，而不是只保留布尔结果。安全策略应以显式、可版本化 taxonomy 管理，允许项目按场景替换或扩展。Llama Guard 更适合作为可观测的风险传感器，而不是最终授权者；高风险动作仍需要权限、状态机或人工确认共同裁决。
