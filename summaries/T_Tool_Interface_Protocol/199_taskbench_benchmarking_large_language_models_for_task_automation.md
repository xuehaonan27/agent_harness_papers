# TaskBench: Benchmarking Large Language Models for Task Automation

## 原 PDF 链接
https://proceedings.neurips.cc/paper_files/paper/2024/file/085185ea97db31ae6dcac7497616fd3e-Paper-Datasets_and_Benchmarks_Track.pdf

## 核心一句话
TaskBench 用 Tool Graph 和 Back-Instruct 构造任务自动化 benchmark，把能力拆成任务分解、工具选择和参数预测三段，并显式评估工具依赖边。

## 解决的问题/问题模型
真实任务自动化不是单独选择一个 API，而是把用户请求分解成多个子任务，选择工具，连接工具依赖，再预测每个工具参数。论文将工具集合建模为有向图 `G=(T,D)`，节点是工具，边表示时间或资源依赖；模型需要从自然语言请求还原任务步骤和工具调用图。

## 核心思想
先人工或规则构造可信 Tool Graph，再从图中采样 node/chain/DAG 子图，反向让 LLM 生成符合该调用骨架的用户请求、任务步骤和参数化调用图。这比从空白 prompt 自发生成任务更能控制复杂度和依赖结构。

## 方法/系统/算法精华
- 三个领域：Hugging Face tools（23 节点、225 边）、Multimedia tools（40 节点、449 边）、Daily Life APIs（40 节点、1560 边）。
- 子图结构分为 node、chain、DAG，采样工具数 1 到 10，用于覆盖单工具、线性流水线和复杂依赖。
- Back-Instruct 分两步：先由采样子图生成自然语言用户指令，再补全 task decomposition steps、最终 tool invocation graph 和参数。
- 质量控制包含 LLM-based/self-critic、rule-based critic 和人工验证，检查生成图与采样图的节点/边一致性。
- TaskEval 评估三类能力：任务分解用 ROUGE-1/2/L；工具选择用 node F1、edge F1、chain 的 NED；参数预测用 t-F1（参数名）和 v-F1（参数名+值）。

## 实验与发现
- 数据规模为 Hugging Face 12,217、Multimedia 8,904、Daily Life 7,150，共 28,271 条；平均每条约 3.47/3.68/3.82 个节点。
- 人工质量评分中，Back-Instruct overall 3.85，高于去边版本 3.44 和 Self-Instruct 2.61；说明边依赖是生成复杂、自然任务的关键。
- 工具选择上，edge prediction 明显难于 node prediction，论文总结各模型边 F1 通常比节点 F1 低约 20%。GPT-4 在三个领域 overall n-F1/e-F1 分别为 81.54/54.70、90.90/69.27、96.91/80.53。
- 参数预测中 GPT-4 仍最稳，overall v-F1 在 Hugging Face/Multimedia/Daily Life 为 60.86/72.31/71.14；开源模型在参数值预测上普遍掉队。
- 随工具数增长，GPT-4 的 graph accuracy 明显下降：单节点为 96.16，3 节点为 60.39，5 节点为 41.58，8 节点为 25.00。
- TaskEval 与人工排名强相关，平均 Kendall τ=0.89、Spearman ρ=0.78。
- few-shot 能提升多维指标，例如 CodeLlama-13B 从 0-shot 到 2-shot 的 n-F1 和 v-F1 分别提升约 20.78% 和 21.82%。

## 局限/适用边界
数据主要由 GPT-4 合成，仍可能带生成模型偏差。评测偏向结构匹配和参数预测，未充分执行真实工具链的副作用和运行错误。ROUGE 对任务分解语义质量只是近似。三个领域覆盖有限，复杂企业系统中的权限、失败重试和异步执行未被充分建模。

## 对 Agent Harness Engineering 的启发
Agent harness 应把 workflow 显式表示为 typed dependency graph，而不是只保留线性 plan。评测要分开看 decomposition、tool routing、dependency edge、parameter binding 和最终执行。基于已知工具图反向生成测试请求，是构造可控复杂度回归集的实用方法；复杂度指标应随节点数、边数和 DAG 类型分层报告。
