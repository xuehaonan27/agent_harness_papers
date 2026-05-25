# EASYTOOL: Enhancing LLM-based Agents with Concise Tool Instruction

## 原 PDF 链接
https://aclanthology.org/2025.naacl-long.44.pdf

## 核心一句话
EasyTool 把冗长、不一致、不完整的工具文档压缩并重写成统一 tool instruction，包含简洁功能描述、函数指南和参数示例，从而同时降低 token 成本和工具调用错误。

## 解决的问题/问题模型
真实工具文档往往来自不同平台，格式不统一，包含大量无关元信息，且缺少“什么场景用什么函数、参数怎么填”的示例。LLM 在工具选择和执行时因此出现工具名幻觉、参数错误和上下文浪费。论文把问题建模为：给定原始文档，生成更适合 LLM 读取的工具说明卡，并替换原文档用于检索、选择和执行。

## 核心思想
LLM 已经擅长 follow instruction，因此与其让模型读人类开发者文档，不如先把文档翻译成面向模型的 instruction：保留核心功能，统一结构，补齐每个函数的使用场景和参数 JSON 示例。

## 方法/系统/算法精华
- Tool Description Generation：用 ChatGPT 将原始文档转成简洁描述，只保留工具用途和内置函数功能。
- Tool Function Guidelines Construction：对每个函数生成一个具体 scenario 和参数取值示例；若无参数则输出空参数结构。
- 通过真实执行参数确认 guideline 示例可用。
- 人工评估 100 个 ToolBench 描述和 100 个功能 guideline，正确性/合理性达到 100%，Fleiss κ=0.97。
- EasyTool 输出用于三种场景：ToolBench QA 工具使用、RestBench Web 服务路径规划、FuncQA 数值推理工具使用。

## 实验与发现
- Token 压缩非常明显：ToolBench 平均文档 2530 tokens，经 EasyTool 后 748 tokens，减少 70.43%；RestBench 3881 -> 103 tokens，减少 97.35%。
- ToolBench 上，GPT-4o + EasyTool 平均 pass/win/success 为 76.8/85.8/77.0，高于 GPT-4o + DFSDT 的 66.3/71.8/63.8。
- Llama-3.1-8B-Instruct 从 ReACT 1.5/0.0/0.0 和 DFSDT 10.0/17.5/5.5，提升到 EasyTool 72.0/81.5/48.5，说明好文档能让小模型越过工具理解门槛。
- Llama-3.1-70B + EasyTool 平均 success 65.0，GPT-4 + EasyTool 为 70.0，ChatGPT + EasyTool 为 52.8，均明显高于各自 ReACT/DFSDT baseline。
- 工具检索中，用 EasyTool 描述替换 Ada 原描述后，平均 NDCG@1/@5 从 45.7/38.8 提升到 76.7/85.6，接近或超过 BERT retriever 的 75.0/82.5。
- 人工错误分析显示，原文档下 ChatGPT 有 8% 工具名错误和 25% 参数错误；EasyTool 加 1-3 个示例后工具名错误为 0，参数错误降到 6%/5%。GPT-4 参数错误从 17% 降到 1%。
- FuncQA 上，ChatGPT + EasyTool one-hop/multi-hop accuracy 为 91.66/48.53，Error 2.34，优于 ReAct 的 85.00/41.17，Error 9.38；Vicuna-30B 也从 ReAct 45.00/7.35，Error 20.31 提升到 65.00/11.76，Error 10.15。

## 局限/适用边界
EasyTool 只处理能放入 ChatGPT 上下文的单份工具文档，超长文档需要额外预处理。它没有建模工具之间的依赖关系，而这对路径规划很重要。方法依赖目标模型具备 instruction-following 能力；弱模型可能仍无法利用高质量说明。

## 对 Agent Harness Engineering 的启发
工具接入不应直接暴露原始 README/OpenAPI/RapidAPI 文档，而应先编译成模型友好的 action card：用途、函数列表、参数 schema、典型场景、最小示例。Harness 应同时维护“检索描述”和“执行指南”，并监控工具名错误、参数错误、token 成本三类指标。文档压缩本身可以成为工具可用性的关键优化。
