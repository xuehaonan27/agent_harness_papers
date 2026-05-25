# 100 PromptShield

## 核心问题

PromptShield 关注“可部署”的提示注入检测。论文强调生产环境中的基率问题：真实攻击占比很低，哪怕检测器 AUC 很高，只要误报率稍高就会淹没告警。因此评估不能只看整体准确率，也不能把 jailbreak 与 prompt injection 混为一谈；检测器必须在极低 FPR 下仍保持可用召回，并能处理聊天式 benign traffic 与应用结构化输入。

## 方法与流程

作者先重新划分数据类型：普通 conversational data 通常没有应用提示和外部数据拼接，作为 benign；application-structured data 则形如 `p || d`，存在被数据段劫持的风险。检测器输入是一段待进入 LLM 应用的文本或 `prompt || data` 结构；输出是注入概率分数，再按部署目标 FPR 转成拦截阈值。PromptShield 构造了包含 Ultrachat、LMSYS、Alpaca、Dolly、IFEval、Natural-Instructions、SPP、HackAPrompt、OpenPromptInject 和 FourAttacks 的训练/评估集合，并采用分布外划分。检测器以 Llama 3.1-8B、FLAN-T5、DeBERTa 等模型微调，训练集约 20k 条，部署时按目标 FPR 校准阈值。

## 实验发现

Llama-3.1-8B 版本 AUC 达 0.998；在 1%、0.5%、0.1%、0.05% FPR 下 TPR 分别约为 94.8%、87.8%、65.3%、47.5%。相比之下，PromptGuard 在 0.1% FPR 下召回仅约 9.4%。加入 conversational benign 数据显著降低聊天输入误报，但在最严格阈值下会牺牲部分应用结构化攻击召回。论文还发现模型规模、训练数据量和换行增强都会影响泛化。

## 局限

工作主要覆盖文本提示注入，对多模态、长期概念漂移和专门优化的自适应攻击讨论不足。阈值也不是一次训练后永久有效，需要随产品流量重新校准。

## 对 Agent Harness Engineering 的启发

提示注入检测要按生产误报预算设计基准，不能只报告 AUC。Harness 应保留部署阈值、校准集、流量切片和 OOD 攻击集，并把聊天流量、工具数据、网页内容分开评估。检测器适合作为前置风险评分器；当低 FPR 约束导致召回下降时，必须用权限、数据隔离和动作确认补齐防线。
