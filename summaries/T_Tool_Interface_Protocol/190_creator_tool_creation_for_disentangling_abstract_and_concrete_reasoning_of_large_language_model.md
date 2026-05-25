# CREATOR: Tool Creation for Disentangling Abstract and Concrete Reasoning of Large Language Models

## 原 PDF 链接
https://aclanthology.org/2023.findings-emnlp.462.pdf

## 核心一句话
CREATOR 把“先抽象出可复用工具”与“再针对当前题目调用工具”拆成独立阶段，让 LLM 用代码创建工具、执行并根据错误修复，从而减少临场隐式推理的脆弱性。

## 解决的问题/问题模型
传统 tool-use 方法假设已有合适 API，但新问题常没有现成工具；同时模型在一次响应中既规划又计算，容易在复杂数学、表格题中出错。论文把问题建模为：给定一个自然语言问题，模型先创建通用工具函数，再决定如何用具体参数调用，执行代码并在失败时修复工具或调用逻辑。

## 核心思想
把抽象推理和具体推理解耦。Creation 阶段只关注问题类型的共性，生成通用代码工具；Decision 阶段只关注当前实例的细节和参数；Execution 阶段由解释器给出客观反馈；Rectification 阶段用 traceback 或输出错误修正代码。

## 方法/系统/算法精华
- 四阶段流水线：Creation、Decision、Execution、Rectification。
- Creation 用 few-shot prompt 让 ChatGPT 生成带文档和实现的 Python 函数，强调通用性而非特定数值。
- Decision 阶段把已创建工具作为可调用接口，生成具体调用代码并打印最终答案。
- Execution 不调用 LLM，直接拼接工具实现和调用代码运行，捕获 stdout 与 traceback。
- Rectification 根据错误类型修复工具实现或调用决策；若执行成功则抽取打印答案评测。
- Creation Challenge 数据集包含 2K 个现有工具或库难以直接解决的问题，用来专门考察工具创建能力。

## 实验与发现
- 在 MATH 上，CREATOR w/o CoT 平均 accuracy 59.7，高于 PoT w/ rectification 的 53.9、Tool Use w/ CoT 的 43.0 和 Vanilla CoT 的 37.9。
- 在 TabMWP 上，CREATOR w/ CoT 达到 94.7，高于 PoT w/ rectification + CoT 的 87.3；CREATOR-Entangled w/ CoT 为 93.5，说明拆分 creation/decision 仍有收益。
- Creation Challenge 中，CREATOR no hint 为 63.8，utility hint 为 67.2，all hint 为 75.7；更多工具用途和输入输出提示能显著提升创建质量。
- Rectification 约带来 10% 左右相对提升，说明执行反馈不是附属功能，而是工具创建闭环的一部分。
- 工具迁移实验中，正常创建 accuracy 63.0%，把同一核心知识工具迁移到相似问题后提升到 78.3%，增加 15.3%；100 组中 39 组变好，2 组变差。
- 论文还观察到 CoT 与代码推理并非总兼容：MATH 中 CoT 可能诱导自然语言思路污染程序实现，而 TabMWP 的简单算术中 CoT 更有帮助。

## 局限/适用边界
实验集中在 MATH、TabMWP 和 Creation Challenge，主要依赖 ChatGPT 的代码能力。生成代码需要安全执行环境，且工具正确性只由当前题或少量样例验证，不能保证泛化。创建工具的 bias、可解释性和维护责任仍需额外治理。

## 对 Agent Harness Engineering 的启发
Agent harness 可以把技能生命周期拆成 authoring、validation、invocation、repair，而不是把所有逻辑塞进一次模型调用。对重复任务，应把成功的抽象工具登记为可复用 skill，并保留生成依据、测试样例和错误修复历史。代码执行反馈和 traceback 应进入修复回路，但必须在隔离沙箱中运行。
