# Meta-Harness: End-to-End Optimization of Model Harnesses

## 原 PDF 链接

https://arxiv.org/pdf/2603.28052

## 核心一句话

Meta-Harness 把 harness 本身当作可搜索的程序，通过让 coding-agent proposer 读取所有历史代码、分数和执行轨迹来自动优化 prompt、检索、记忆和编排逻辑。

## 解决的问题/评测对象

论文评测 harness engineering 的自动化：在固定底座模型下，搜索围绕模型的上下文管理、检索策略、记忆更新和 agent orchestration 代码，提升在线分类、RAG 数学推理和 agentic coding。

## 核心思想

现有 prompt/text optimizer 往往只看标量分数、短摘要或当前候选，无法把长执行轨迹中的失败追溯到 harness 决策。Meta-Harness 让 proposer 通过文件系统选择性读取历史候选的源码、分数和 raw traces，再提出新 harness；外层只负责评测、记录和维护 Pareto frontier。

## 方法/指标/基准设计精华

- 目标：对固定模型 `M` 和任务分布 `X`，寻找最大化期望 reward 的 stateful harness `H`；多目标时用 Pareto dominance（如 accuracy vs context cost）。
- 外循环：初始化候选 harness；评测并写入文件系统；每轮 proposer 查询历史源码/分数/trace，生成新 harness；接口验证后评测；最终在 frontier 上做 test-set evaluation。
- 实现：每个 harness 是单文件 Python 程序；proposer 为 Claude Code + Opus 4.6；典型运行约 20 轮、60 个候选。
- 关键设计：不把历史压缩进固定 prompt，而是让 proposer 用 grep/cat 等工具按需导航。TerminalBench-2 run 中 proposer 每轮中位读取 82 个文件，源码和执行 trace 各约占 40%。

## 实验与发现

在线文本分类中，Meta-Harness 在 LawBench、Symptom2Disease、USPTO-50k 上平均 test accuracy 48.6%，超过 ACE 40.9% 和 MCE 40.0%，同时只用 11.4K 额外上下文 token，而 ACE/MCE 分别约 50.8K/28.5K。OOD 9 个分类集上平均 73.1%，高于 ACE 70.2%。Ablation 显示 raw trace 关键：scores-only 中位/最佳 34.6/41.3，scores+summary 为 34.9/38.7，full Meta-Harness 为 50.0/56.7。数学 RAG 中，单个搜索出的 BM25 路由/重排 harness 在 200 道 IMO-level held-out 题上跨 5 个 held-out 模型平均比 no retriever 高 4.7 点，并比固定 BM25 平均高 1.3 点。TerminalBench-2 中，Opus 4.6 下 76.4% pass，超过 Terminus-KIRA 74.7%；Haiku 4.5 下 37.6%，超过 Goose 35.5%，成为该组最高。

## 局限/适用边界

主要实验依赖一个很强的 proposer（Claude Code/Opus 4.6），不同 proposer 的效果未系统研究。TerminalBench-2 搜索集和最终评测同为 89 题，虽做人工和 regex 泄漏审计，仍有 benchmark-specific overfitting 风险。搜索运行产生大量日志和评测成本；自动发现的 harness 仍可能针对公开 benchmark 过度特化。

## 对 Agent Harness Engineering 的启发

Harness 不只是固定脚手架，而是可优化程序。要让优化可信，必须保留 raw traces、源码 diff、分数和验证结果，区分 search set 与 held-out test，并审计 hard-code/leakage。多目标 frontier（准确率、上下文成本、延迟、风险）比单一分数更适合 agent harness 优化。
