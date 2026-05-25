# An LLM Compiler for Parallel Function Calling

- 原 PDF 链接：[https://arxiv.org/pdf/2312.04511](https://arxiv.org/pdf/2312.04511)

## 核心一句话

LLMCompiler 把多工具调用从 ReAct 式逐步循环改成“先编译任务 DAG、再并行执行、必要时动态重规划”，显著降低延迟和调用成本。

## 解决的问题/问题模型

ReAct agent 每次工具调用后都要等待观察并再次调用 LLM，即使多个工具调用彼此独立也只能串行执行。这造成高延迟、高成本、过早停止和循环错误。论文关注的问题是：如何让 LLM 生成可并行执行的函数调用计划，并在依赖结果出现后再局部重规划。

## 核心思想

把 LLM 看成 planner/compiler：它将用户请求编译为带依赖的任务列表，运行时像执行 DAG 一样调度工具。独立任务并行执行，依赖任务通过 `$id` 引用前序结果，最后用 join/finish 汇总。

## 方法/系统/算法精华

LLMCompiler 包含 Function Calling Planner、Task Fetching Unit 和 Executor。用户提供工具定义和少量 planner 示例后，Planner 输出类似程序 IR 的编号任务：`idx`、工具/函数名、参数、依赖和 `$idx` 占位引用。Task Fetching Unit 贪心监听任务流，一旦某个任务的所有 `$idx` 依赖已完成，就把上游结果替换进下游参数并分发给 Executor。Executor 异步运行用户提供的工具，并为不同任务维护独立 task memory，避免并发任务互相污染上下文。

系统支持 streaming planner：计划尚未完整生成时，Task Fetching Unit 就可以消费 planner 的流式输出，已经就绪的任务可以先执行，用工具执行时间隐藏 planner 延迟。对 Game of 24 等需要中间结果影响后续决策的任务，系统会把已有结果反馈给 Planner 触发动态重规划，新计划继续进入同一 Task Fetching Unit/Executor 循环，直到 joiner 判断可以生成最终答案。

## 实验与发现

HotpotQA 和 Movie Recommendation 主要覆盖“多个独立检索/工具调用后汇总”的并行模式；自建 ParallelQA 覆盖更复杂的依赖图，包括多个可并行分支和下游聚合。HotpotQA 上，GPT 版本相对 ReAct 有约 1.80x 加速且准确率相近；LLaMA-2 70B 版本准确率还高于 ReAct。Movie Recommendation 上，GPT 准确率高于 ReAct，速度约 3.74x，成本约降低 6.73x。

自建 ParallelQA 含 113 个样例，专门测试非平凡函数调用图；GPT 约 2.15x 加速、4.65x 成本降低；LLaMA 版本准确率和速度均优于 ReAct。Game of 24 中，动态重规划让 GPT 和 LLaMA 都有约 2x 到 3x 加速而不损害成功率。WebShop 中，LLMCompiler 明显提升成功率，并相对 LATS/LASER 有较大速度优势。附录的 streaming 消融显示，计划流式输出在 ParallelQA 等长工具任务上尤其能降低端到端延迟。

失败分析显示，ParallelQA 中 Planner 只贡献约 8% 失败，Executor 约 64%，最终答案约 28%。这说明并行计划本身不是主要瓶颈，工具执行和结果综合仍是关键。

## 局限/适用边界

Planner 和最终 join 仍是不可并行开销，整体加速受最长依赖链、慢工具 straggler 和 planner 生成质量限制。DAG 计划可能错误，工具规格和 few-shot 示例质量会显著影响结果。强交互式、需要连续探索或依赖环境反馈的任务不一定适合一次性静态计划；这类任务必须依赖动态重规划，否则错误早期计划会放大到后续执行。

## 对 Agent Harness Engineering 的启发

Agent Harness 应内置 DAG 调度、依赖变量、异步执行、join 和动态重规划能力，而不只提供 thought-action-observation 循环。多工具任务的指标应包含总延迟、LLM 调用次数、工具并发度、关键路径和失败归因。默认执行模型可以是“先静态计划，遇到不确定结果再重规划”。
