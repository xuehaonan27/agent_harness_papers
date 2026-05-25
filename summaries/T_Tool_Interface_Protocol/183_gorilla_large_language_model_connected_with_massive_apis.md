# Gorilla: Large Language Model Connected with Massive APIs

## 原 PDF 链接
https://arxiv.org/pdf/2305.15334

## 核心一句话
Gorilla 用 APIBench + Retriever-Aware Training 让 LLaMA-7B 学会在大规模、会变化的 API 文档中生成更准确的 API 调用，并用 AST 子树匹配把“选错 API”和“幻觉 API”分开评估。

## 解决的问题/问题模型
论文针对自然语言到 API 调用的问题：给定用户需求和可选 API 文档，模型需要选择正确 API、填对参数、遵守约束，并在 API 版本或文档变化时仍能调用正确接口。难点是 API 数量巨大、功能重叠、文档持续更新，通用 LLM 容易编造不存在的函数、仓库名或参数。

## 核心思想
不要只把检索结果塞进 prompt，而要在训练时就让模型见到“检索文档可能相关也可能错误”的情形。RAT 在用户指令后追加检索到的 API 文档，但输出仍以真实 API 为监督，使模型学会判断检索上下文是否可信，并在可信时利用其新细节、不可信时回退到内化知识。

## 方法/系统/算法精华
- 构建 APIBench，覆盖 HuggingFace、TorchHub、TensorHub 约 1600 个机器学习 API，并用 self-instruct 生成自然语言指令到 API 调用的数据。
- Gorilla 是 LLaMA-7B 指令微调模型，支持 zero-shot 和检索增强两种推理模式；检索器包括 BM25、GPT-Index 和 oracle。
- RAT 训练样本格式为“用户需求 + retrieved_API_doc_JSON -> 正确 API 调用”，显式训练模型处理检索噪声。
- 评测用 AST 子树匹配识别候选调用是否匹配参考 API；若调用不属于数据库中任何 API 子树，则记为 hallucination；若属于库中 API 但功能不对，则记为 wrong API error。
- 额外测试约束感知 API 调用，例如要求模型选择满足 ImageNet top-1 accuracy 下限的模型 API。

## 实验与发现
- zero-shot 下 Gorilla 在 TorchHub/HuggingFace/TensorHub 的 overall accuracy 分别为 59.13/71.68/83.79，明显高于 GPT-4 的 38.70/19.80/18.20；幻觉率也低得多，例如 TensorHub 5.40 vs GPT-4 78.65。
- oracle 检索下 RAT-Gorilla 达到 67.20/91.26/94.16，说明检索质量是上限瓶颈；BM25 有时会伤害准确率，GPT-Index 更稳定但仍低于 oracle。
- 手工抽样 100 个 Gorilla 生成结果验证 AST 指标，AST accuracy 78% 与人工判断 78% 一致；真正执行时 72% 成功，剩余差距主要来自依赖、环境和辅助代码而非 API 语义。
- 约束调用任务中，各模型准确率都会下降，但 Gorilla 在 zero-shot 的 accuracy-constraint 子项最高，检索条件下能与强闭源模型接近。
- 3-shot prompting 提升 GPT-3.5/GPT-4 的函数调用格式，但 Gorilla zero-shot 平均仍更强，说明 API 调用能力更像需要专门训练的行为，而不只是 few-shot 格式学习。

## 局限/适用边界
APIBench 主要是单 API 调用和机器学习 API，不能代表复杂多步事务型工具调用。HuggingFace API 空间无法穷尽，评测有近似。RAT 的收益强依赖检索器召回；错误检索仍可能拖累模型。论文也显示生成的辅助代码会被运行环境、依赖和硬件影响。

## 对 Agent Harness Engineering 的启发
工具调用链路应把“检索是否正确”和“模型是否会调用”分开度量；对工具幻觉要有 AST/schema 级别的离线校验。检索结果应被视为不可信输入，训练和运行时都要让模型或路由器能拒绝错误文档。对版本化工具，harness 应保留文档快照、API AST/签名索引和约束字段，使路由、调用和评测都能跟随文档演化。
