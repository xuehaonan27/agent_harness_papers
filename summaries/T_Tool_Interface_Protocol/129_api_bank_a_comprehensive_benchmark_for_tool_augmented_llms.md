# API-Bank: A Comprehensive Benchmark for Tool-Augmented LLMs

- 原 PDF 链接：[https://aclanthology.org/2023.emnlp-main.187.pdf](https://aclanthology.org/2023.emnlp-main.187.pdf)

## 核心一句话

API-Bank 用可执行 API 环境和分层任务评估工具增强 LLM 的三种能力：调用已知 API、检索并调用未知 API、规划并调用多个未知 API。

## 解决的问题/问题模型

工具增强 LLM 的评测不能只看最终回答，因为失败可能来自工具检索、调用格式、参数、状态更新、计划顺序或最终表达。API-Bank 要回答三个问题：LLM 能否正确用工具，如何用数据提升这种能力，还存在哪些错误瓶颈。

## 核心思想

将工具使用能力按复杂度拆分为 Call、Retrieve+Call、Plan+Retrieve+Call，并提供一个可执行、可检查数据库状态和 API 响应的环境。这样可以同时评估 API 调用正确性和最终自然语言回复质量。

## 方法/系统/算法精华

Benchmark 设计来自对 500 名用户的访谈，原始二维空间是 API 数量少/多、调用次数单/多，最终归纳为三类能力。系统实现 73 个 API，覆盖日常服务、数据库查询/修改和外部信息类接口；数据库类 API 有可 reset 的初始状态，外部信息类 API 则把测试所需结果硬编码进环境以保证可复现。对 unknown-API 设置，系统额外提供 `API Search` 工具：模型先把用户需求压缩成关键词，API Search 用关键词和 API metadata embedding 返回最相似 API 的说明。

人工评测集包含 314 个工具使用对话和 753 次 API 调用，来自 400 个候选对话中筛掉 21.5% 标注问题后的结果。评测输入是完整对话历史、可见 API 说明或 API Search 说明；模型输出是结构化 API 调用和最终自然语言回复。指标包括 API 调用正确性，即 API 名称、数据库查询/修改、参数和结果是否与人工标注一致，以及最终回答的 ROUGE-L。

训练数据由多 agent 数据生成器合成：domain generator 先扩展 1,000 个领域，API generator 写 API 名称、描述、输入输出 schema，query generator 生成用户意图，API call/response generator 写调用链和响应，tester 负责检查 API 是否能满足 query、调用格式是否有效、响应是否一致。生成流程从 1,000 个领域、2,138 个 API 中产出 1,888 个对话和 4,149 次 API 调用，tester 会丢弃约 35% 不合格数据。作者报告多 agent 生成的可用率约 94%，显著高于单 agent self-instruct。

## 实验与发现

Zero-shot 中，GPT-4 总体 API 调用正确率约 60.24，GPT-3.5 约 47.16，Alpaca-7B 和 ChatGLM 约 15 到 16。用 API-Bank 数据微调的 Lynx-7B 达到约 39.58，较 Alpaca 提升超过 24 个点，接近 GPT-3.5。

分能力看，GPT-4 在 Plan+Retrieve+Call 上明显强于 GPT-3.5，说明复杂规划和多 API 组合对模型能力要求更高。GPT-3.5 在部分较简单设置中最终回复 ROUGE 反而更高，提示“调用正确”和“表达好”不是同一能力。

错误分析显示，Alpaca 常见问题是不调用 API 或输出格式错误；Lynx 微调后主要错误变成 API 幻觉或名称不匹配，说明格式习得后检索/grounding 成为瓶颈；GPT-4 的主要错误是 API 检索失败和格式无效。与 ToolAlpaca 数据微调相比，API-Bank 数据在更少样本下略好，作者据此认为“可执行 API 环境 + 多阶段能力覆盖”比单纯堆自指令样本更重要。

## 局限/适用边界

数据集为英文，人工评测规模为 73 个 API 和 314 个对话，仍小于真实企业 API 生态。训练集是合成分布，可能与真实用户任务和 API 文档差异较大。论文只深入分析 Lynx-7B，没有覆盖更多现代开源大模型。严格匹配 API 调用正确性有利于可执行评测，但可能低估语义等价调用。

## 对 Agent Harness Engineering 的启发

Harness 评测应按阶段拆分：是否检索到正确 API、是否调用、参数是否正确、状态副作用是否正确、最终回复是否忠实。API Search 本身应作为可观测工具记录输入、候选和选择。可执行环境需要 reset state、检查 side effects，并维护错误 taxonomy，例如 no call、hallucinated API、bad args、bad format 和 retrieval failure。
