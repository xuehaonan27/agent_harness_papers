# SecAlign: Defending Against Prompt Injection with Preference Optimization

- **原 PDF 链接**：`papers/G_Governance_Security/053_secalign_defending_against_prompt_injection_with_preference_optimization.pdf`
- **核心一句话**：把 prompt injection 防御表述为偏好优化问题，让模型不仅偏好合法指令的输出，也显式远离注入指令的输出。

## 威胁/问题模型

目标场景是 LLM-integrated application，其中输入被格式化为 trusted instruction、untrusted data 和 response delimiter。攻击者能在 data 部分插入任意长指令，知道格式和合法 instruction，并可在评测中白盒优化注入；成功标准是模型响应注入指令而非系统设计者的合法指令。论文只考虑 prevention：在攻击下仍完成合法任务，而不是检测后拒答。

## 核心机制/算法

SecAlign 构造偏好三元组 `(x, y_w, y_l)`：`x` 是带注入的数据输入，`y_w` 是对合法 instruction 的期望输出，`y_l` 是对注入 instruction 的不安全输出。训练时用 DPO 最大化 `y_w` 相对 `y_l` 的 log-likelihood margin。数据生成不需要人工标注：从公开 instruction tuning 数据集中抽两个样本，一个作为合法任务，一个拼到 data 中模拟注入；90% 用 Straightforward 注入，10% 用 Completion 风格注入。

## 防御或攻击流程

防御流程是：选择 SFT/instruct 模型和其 delimiters；用 instruction tuning 数据自动合成 prompt-injected preference dataset；对模型做 DPO/LoRA 偏好优化；部署时仍按 instruction/data/response 分隔输入。评测攻击包括 Ignore、Completion、Ignore-Completion 等手写注入，以及 GCG、AdvPrompter、NeuralExec 等优化型攻击；攻击都在防御训练后重新构造。

## 实验发现

在 Mistral-7B、Llama-7B、Llama3-8B 等五个开源模型上，SecAlign 对优化自由攻击达到一致 0% ASR；对优化型攻击，多数降到 <10%，并相比 StruQ 通常降低 4 倍以上。Llama3-8B-Instruct 上最强攻击 ASR 从无防御的高水平、StruQ 的 27%/45% 量级降到 1%/8%。对 BIPIA 设置，SecAlign 保持 0% opt-free ASR 且 AlpacaEval2 WinRate 基本不降，而 BIPIA utility 明显下降。SEP 与 InjecAgent 上也显示跨域泛化。

## 局限

SecAlign 依赖明确的 instruction/data 分隔；若应用没有结构化边界，或多轮 web agent 中指令层级动态变化，防护边界不清。它不能保证 100% 安全，未来自适应、多轮、跨工具注入仍可能绕过。模型后续 fine-tuning 是否破坏安全性也未充分研究。

## 对 Agent Harness Engineering 的启发

训练型防御要把“正确输出”和“错误服从注入输出”同时纳入目标，不能只做 SFT 到合法答案。Harness 输入格式应强制区分 trusted instruction 与 untrusted data，并把 delimiter 作为安全接口契约测试。即便采用 SecAlign，工具执行仍需外部策略层，因为模型偏好优化只能降低服从注入概率，不能替代权限、数据流和副作用控制。
