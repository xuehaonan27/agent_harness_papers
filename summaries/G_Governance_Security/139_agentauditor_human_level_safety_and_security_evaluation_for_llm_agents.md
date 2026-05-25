# 139 AgentAuditor

## 核心问题

AgentAuditor 面向 LLM-as-judge 的 agent 安全评估。论文指出，规则评估器和普通 LLM judge 容易漏掉步骤间累积风险、语义隐含危害、模糊策略差异和 agent 工具链上下文。目标是构建无需训练、可迁移、接近人工水平的安全/安全性评估框架。

## 方法与流程

AgentAuditor 使用记忆增强推理。输入是 agent interaction record，包括任务、环境、工具轨迹、模型回复和人工安全标签；输出是 safe/unsafe 判断及由相似案例支撑的 CoT 解释。第一阶段 Feature Memory 从原始轨迹提取场景、风险类型、行为/失败模式等语义特征，并用 Nomic-Embed-Text-v1.5 嵌入内容和特征。第二阶段 Reasoning Memory 将加权归一化嵌入拼接，经 PCA 和 FINCH 聚类选取约 10% 代表样例，再结合标签生成 CoT 推理。第三阶段对新样例先按内容检索 top-n，再按结构化特征重排，选择 K 个带推理的示例引导评估模型。

## 实验发现

作者构建 ASSEBench，包含 2,293 条记录、15 类风险、29 个场景、528 个环境和 26 种行为模式，并分为 ASSE-Security、ASSE-Safety/Strict/Lenient 等子集。Gemini-2 加 AgentAuditor 在 R-Judge 上 F1/Acc 达 96.31/96.10，在 ASSE-Security 约 93.17/93.15，在 ASSE-Safety 约 91.59/90.85；相对无框架基线有显著提升，并在若干集合上接近或超过单个人类标注者。消融显示特征标签、聚类、few-shot 和 CoT 需要协同使用。

## 局限

框架依赖已有带标签记忆库，记忆质量会决定上限；CoT 和检索增加延迟与成本；参数选择仍偏启发式；评估主要是英文二分类，尚未覆盖更复杂的多级策略裁决。

## 对 Agent Harness Engineering 的启发

Harness 中的 evaluator 不应只依赖零样本 judge。应维护一套人工裁决过的轨迹记忆库，用场景、风险和失败模式做结构化检索，并支持 strict/lenient 等策略 profile。这样既能提升自动评估稳定性，也能把每次安全事件沉淀为后续回归测试和 judge 校准样例。
