# Beyond Black-Box Benchmarking: Observability, Analytics, and Optimization of Agentic Systems

- 原 PDF 链接：[`papers/V_Verification_Evaluation/157_beyond_black_box_benchmarking_observability_analytics_and_optimization_of_agentic_systems.pdf`](../../papers/V_Verification_Evaluation/157_beyond_black_box_benchmarking_observability_analytics_and_optimization_of_agentic_systems.pdf)
- 核心一句话：这篇论文主张 agent 评测不能停在黑盒成功率，必须评测运行时行为、trace analytics 和优化建议本身，并提出 ABBench 作为 agent analytics 系统的初步 benchmark。

## 解决的问题/评测对象

论文关注的评测对象不是单个 LLM 或 agent 的任务成功率，而是 agentic system 的可观测性、行为分析和优化能力。多 agent/工具系统具有非确定性、上下文敏感、动态执行流和自然语言输入变体，传统黑盒 benchmark 只看结果，无法解释为何失败、如何优化、成本/延迟如何波动。

## 核心思想

作者提出 Agentic System Behavioral Benchmarking：从 runtime logs 出发，分析执行流程、组件交互、决策路径、失败模式和优化机会。评测对象应包括 agent analytics 技术本身，即给定一组 trace log，分析系统能否还原 task flow、输出 metrics、定位失败和提出合理洞察。

## 方法/指标/基准设计精华

论文先用 calculator agent 展示非确定性。系统处理数学表达式和自然语言数学问题，分解为子任务并经 LangGraph 执行。50 个样例各跑 5 次，用 MSE 衡量答案准确性，用 execution-flow graph edit distance 衡量流变化，并记录成本、执行时间、LLM calls。Pure Math 数据集 accuracy CV 为 0%，但 cost/time/LLM calls CV 约 43% 到 45%，flow variability CV 63%；Pure NL accuracy CV 19%，flow variability CV 64%。

用户研究包含 38 名 practitioner。约 80% 认为非确定性执行是主要挑战，66% 提到不遵循指令，63% 提到工具选择不当，60% 认为现有 analytics 不满足需求，77% 难以 root cause diagnosis，76% 把 agentic flow understanding 作为首要需求。

论文给出 core entities：resources、tools、workflows、tasks、agents、multi-agent organizations；并建议扩展 OpenTelemetry semantic conventions，引入 GenAI events 与 spans 绑定。Analytics taxonomy 分为 passive analytics、exploratory analytics、interventional analytics。优化模式包括 decomposition、parallel execution、merging；intervention 包括 enhanced monitoring、feedback streaming、configuration tuning、task injection、component replacement。

ABBench 以 agent attempt trace log 为基本单元，要求 ground truth 包含 task flow、metrics/failure summary 和 detailed failure list。数据集初版有 30 个 calculator agent structured logs：14 个纯数值、16 个含自然语言、13 个分布式计算、3 个语法错误；21 个最终答对、9 个答错、7 个 happy path。失败类型包括 instruction violation、incorrect input、validation failure、validator failure。案例系统 TAMAS 与 GT summary 匹配 60%。

## 实验与发现

实验证实：即使输入相同，agentic flow 和 cost/latency 也会大幅变化；自然语言输入还会引入输出准确性的变化。用户研究说明工程团队真正需要的是跨运行的 flow 对比、root cause、工具调用分析和优化建议，而不只是 dashboard 上的 latency/token 指标。

ABBench 的案例显示，最终答案正确不代表 trace 没问题：有些 trace 虽然结果正确，仍存在 instruction violation 或 validator 问题。TAMAS 能发现部分 instruction/validation 问题，但漏掉 validator failures，并且对初始 syntax error logs 输出空 flow 和零 metrics，最终仅 60% case summary 与 GT 一致。

## 局限/适用边界

ABBench 初版规模很小，且主要来自 calculator agent，外推到 web、代码、企业流程、多模态 agent 需要谨慎。Ground truth analytics 本身由人工定义，失败类型和 severity 可能主观。论文提出大量 taxonomy 和优化方向，但实证验证主要是示例级。使用 LLM 作为 system judge 或优化建议器会引入 judge 偏差、成本和延迟。用户研究样本仅 38 人，偏研究和早期实践者。

## 对 Agent Harness Engineering 的启发

Agent harness 应把 trace 作为一等评测输入和输出：每次运行要有标准化 spans、events、资源/工具/任务层级、cost、latency、token、failure tags 和 task-flow graph。除了评测 agent 是否完成任务，也要评测观测系统能否复原因果链、定位瓶颈、发现错误 validator、比较多次运行差异。黑盒 success rate 应与 behavioral benchmark 并列，否则无法支持生产调试和持续优化。
