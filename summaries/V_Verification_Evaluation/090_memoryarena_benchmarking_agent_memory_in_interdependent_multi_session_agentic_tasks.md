# MemoryArena: Benchmarking Agent Memory in Interdependent Multi-Session Agentic Tasks

## 原 PDF 链接

https://arxiv.org/pdf/2602.16313

## 核心一句话

MemoryArena 把记忆评测放进跨 session 的 Memory-Agent-Environment 闭环，证明会静态回忆不等于能在后续行动中正确使用记忆。

## 解决的问题/评测对象

现有 memory benchmark 多测长上下文问答/回忆，agent benchmark 多是单 session 行动任务。MemoryArena 评测带记忆的 LLM agent 能否从早期行动和环境反馈中提炼信息，并在后续相互依赖的子任务中使用这些信息。

## 核心思想

每个任务由多个 session/subtask 顺序组成，后续子任务故意不重复早期约束，必须依赖持久记忆。记忆系统 `M` 在每个子任务中被 retrieve，在子任务结束后 update；成功取决于 memory 是否维护了跨 session 的 latent task state。

## 方法/指标/基准设计精华

- 输入/输出：每个 episode 输入为一组按 session 拆开的 interdependent subtasks、环境初始状态、task agent 和 memory module；每个 session 输出 agent actions、环境 observations、memory read/update 记录、子任务结果和最终任务成功状态。
- 四个环境：Bundled Web Shopping、Group Travel Planning、Progressive Web Search、Sequential Formal Reasoning（数学和物理）。购物任务要求多件商品兼容且满足价格/偏好；旅行任务要求多旅客 JOIN/AVOID 约束和唯一可行计划；渐进搜索要求每个子问题依赖前序信息；形式推理要求跨步骤维护符号定义、定理和中间结果。
- 数据规模：购物 150 组、旅行 270 组、渐进搜索 256 组、数学推理 40 组、物理推理 20 组；平均 action steps 约 57，部分 trace 超过 40k tokens，渐进搜索平均约 122k tokens。
- 比较对象：长上下文 agent（GPT-5.1-mini、GPT-4.1-mini、Gemini-3-Flash、Claude-Sonnet-4.5）、外部记忆系统（Letta/MemGPT、Mem0、Mem0-g、ReasoningBank）、RAG 系统（BM25、text-embedding-3-small、MemoRAG、GraphRAG）。
- 指标：Task Success Rate（SR）、Task Progress Score（PS，完成子任务比例）、Group Travel 的 soft PS、按子任务深度的 SR@k、端到端 latency。
- 记忆类型划分：0D 原始历史/flat RAG，1D 平面抽象/压缩记忆，2D 结构化图/树记忆。

## 实验与发现

整体成功率很低，Group Travel 几乎所有方法 SR/PS 接近 0。Table 3 显示在 GPT-5.1-mini task agent 下，Letta、Mem0、Mem0-g、ReasoningBank、BM25、MemoRAG、GraphRAG 等方法的全局平均 task score 都偏低；GraphRAG 平均约 0.17，Letta 约 0.15，Mem0 约 0.14。长上下文 agent 在多个任务上仍有竞争力且延迟最低；外部记忆或 RAG 并不普遍优于直接长上下文，原因包括表示不匹配、检索失败、记忆系统未与 task agent 联合训练。外部记忆在 Progressive Web Search 和 Formal Reasoning 中更有帮助，因为单 session trace 可超过 120k tokens 或包含长符号推理，长上下文容易 attention saturation。随着 subtask depth 增加，所有方法 SR@k 衰减，说明依赖链越长，当前记忆机制越难维持可用状态。外部记忆延迟最高，RAG 居中，长上下文最低；论文还报告 subtask/task latency 作为诊断指标。

## 局限/适用边界

任务强依赖人工构造和专家标注，难度很高，可能更偏向精确状态跟踪而非开放式记忆。实验以一个 task agent 加不同记忆系统为主，不能穷尽模型-记忆联合优化空间。Web/search 环境、外部 API 和长任务执行成本也会影响复现。

## 对 Agent Harness Engineering 的启发

记忆评测应从“问过去事实”升级为“过去事实能否改变未来行动”。Harness 应记录 session 边界、memory retrieve/update、子任务深度、局部进展和最终成功，并报告 latency。设计 benchmark 时要显式制造跨 session 因果依赖，并用 SR@k/PS 分析记忆随依赖深度的衰减。
