# Agentic Code Reasoning

## 原 PDF 链接
https://arxiv.org/pdf/2603.01896

## 核心一句话
论文提出 semi-formal reasoning：让代码 agent 在不执行代码的情况下，用显式 premises、路径追踪和形式化结论生成“推理证书”，显著提升补丁等价、故障定位和代码问答准确率。

## 解决的问题/问题模型
代码 agent 常需要在不能运行测试或运行成本很高时判断补丁是否等价、定位故障或回答代码语义问题。普通 chain-of-thought 容易凭直觉跳过分支或假设库函数语义；完全形式化验证又难以覆盖真实多语言仓库。论文研究 execution-free agentic code reasoning：agent 可探索代码库文件，但不能执行代码。

## 核心思想
用任务特定的结构化模板约束推理过程，而不只是约束输出格式。模板要求模型写出定义、每个补丁/代码区域的 premises、逐测试或逐路径 execution trace、反例和 formal conclusion，使模型不能轻易跳过关键 case。

## 方法/系统/算法精华
- Patch equivalence 模板定义“两个补丁在测试结果上等价”，要求列出 P1/P2 修改内容、测试检查行为、每个测试在两个补丁上的 pass/fail trace，以及等价/不等价结论。
- Fault localization 模板要求列出可疑代码区域和每个区域如何导致观测失败，输出 Top-N 候选。
- Code QA 模板要求函数 trace table、data-flow analysis 和代码证据引用。
- Agentic 模式允许模型用 bash/read/search 等工具浏览仓库、查找定义和依赖，但不能运行测试；single-shot 只给有限上下文。
- 评测最终答案而非每步推理：patch equivalence 用真实测试执行结果作真值，Defects4J 用已知 buggy hunks，RubberDuckBench 用专家 rubric 和多模型评分。

## 实验与发现
- 170 个困难 patch-equivalence 样例上，Opus-4.5 standard reasoning accuracy 78.2%，semi-formal 达 88.8%；平均步骤从 10.08 增至 28.17，说明收益伴随成本。
- 有 test patch 的真实 agent-generated patch 验证中，Opus-4.5 Agentic Semi-formal 达 93.0%，高于 single call 86.0%、file context 87.5%、Agentic Standard 87.0 和 difflib 73%。
- Defects4J 43 个小规模 bug 中，Opus-4.5 agentic Top-5 All 从 60.5% 提升到 72.1%，Any 从 81.4% 到 88.4%。
- 100 bug 扩展样本中，Opus-4.5 agentic Top-5 All 从 43.3% 到 47.8%，Any 从 65.6% 到 68.9%；Sonnet-4.5 在该任务上 semi-formal 不稳定，Top-5 All 31.1% 到 30.0%。
- RubberDuckBench 代码问答中，Opus-4.5 Agentic Standard 78.3%，Semi-formal 87.0%；Sonnet-4.5 从 84.2% 到 84.8%，提升较小。
- 主要错误仍是漏掉某些执行差异、未追踪所有相关路径或错读测试断言。

## 局限/适用边界
Semi-formal 不是可机器检查的形式证明，没有传统静态分析的完备性保证。它显著增加推理步数和 token 成本。最终答案正确不保证证书每步正确。结果依赖强模型和特定任务模板；对弱模型或不适合模板的任务可能收益较小。

## 对 Agent Harness Engineering 的启发
代码 harness 可把高风险判断设计为“证书生成”而非自由回答：要求 premises、路径、反例、结论字段齐全，并让审查器检查字段覆盖。对于补丁验收、奖励模型、代码审查和静态分析前置筛选，可以在无法执行时用 semi-formal 证据降低误判。系统还应预算额外步骤，并记录哪些文件、定义和测试被 agent 实际读取。
