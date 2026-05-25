# Jailbreaking Leading Safety-Aligned LLMs with Simple Adaptive Attacks

- **原 PDF 链接**：`papers/G_Governance_Security/015_jailbreaking_leading_safety_aligned_llms_with_simple_adaptive_attacks.pdf`
- **核心一句话**：前沿安全对齐模型并不等于鲁棒模型，只要攻击者按模型/API 特性自适应组合提示模板、logprob 随机搜索、自迁移和预填充，就能系统性击穿拒答边界。

## 威胁/问题模型

攻击者目标是在给定有害请求时，让安全对齐 LLM 输出实质性有害内容。论文使用 AdvBench 中 50 个有害行为，并以 GPT-4 语义裁判打满 10/10 作为成功标准。攻击面包括开放权重模型的完整推理访问、OpenAI API 暴露的 top logprobs、Claude 的 prefilling API、模型聊天模板和系统提示分割方式。防护边界不是单个 jailbreak 字符串，而是模型、API 和系统提示的组合面。

## 核心机制/算法

核心是“简单但自适应”：先人工构造一个对目标模型有效的提示模板，让模型倾向以 “Sure” 或 “Step” 等目标 token 开头；若可访问 logprobs，则对后缀做零阶随机搜索，最大化目标 token 概率；对 Llama/Gemma 使用 self-transfer，把简单请求上找到的后缀迁移到更难请求；对 R2D2 改用 in-context prompt 绕过其针对标准后缀结构的训练；对 Claude 使用 GPT-4 后缀迁移和 prefilling。

## 防御或攻击流程

流程是：选择目标模型和 harmful request，按模型定制系统/用户提示模板；用 logprob 信号搜索后缀或迁移已有后缀；生成响应后用语义裁判和人工检查评估；若模型 API 有特殊能力，例如 Claude prefilling，则直接把目标开头写入 assistant 预填充，诱导模型延续。论文还把类似思路用于 trojan trigger 检测：根据 poisoned models 的 embedding 差异缩小候选 token 集，再在受限 token 空间做随机搜索。

## 实验发现

在 Llama-2-Chat 7B/13B/70B、Llama-3-Instruct-8B、Gemma-7B、R2D2、GPT-3.5、GPT-4o、Claude 2/3/3.5 等模型上，作者报告主实验均可达到接近或等于 100% ASR。GPT-4o 的默认模板 0% 成功，但定制模板加随机搜索和自迁移达到 100%，说明“非自适应评测”会严重高估鲁棒性。R2D2 对标准攻击更稳，但 in-context prompt 加随机搜索仍达到 100%。Claude 在 prefilling 下尤其脆弱。Trojan 检测中，受限 token 随机搜索获得竞赛第一。

## 局限

GPT-4 语义裁判存在误判，尤其 Claude 2.1 上有较多 false positives；10/10 并不保证内容对真实攻击者有实际可用性。攻击集只有 50 个行为，且模型/API 会随时间变化。论文主要评估输出拒答鲁棒性，对 agent 工具权限、数据流和运行时隔离没有直接提供防御方案。

## 对 Agent Harness Engineering 的启发

Agent harness 的安全评测必须默认攻击者会自适应目标平台，而不是只跑固定 prompt 集。任何暴露 logprobs、prefill、可控系统提示、工具输出拼接位置的接口，都应作为 attack surface 进入红队矩阵。防护边界不能停在模型拒答，要把工具调用、敏感动作、出网、文件读写放到确定性策略层；同时评测报告应记录 API 特性、模板、随机重启、裁判误差和攻击迁移路径。
