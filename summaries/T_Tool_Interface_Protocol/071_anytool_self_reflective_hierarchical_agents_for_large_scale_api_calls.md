# AnyTool: Self-Reflective, Hierarchical Agents for Large-Scale API Calls

- 原 PDF 链接：[https://proceedings.mlr.press/v235/du24h/du24h.pdf](https://proceedings.mlr.press/v235/du24h/du24h.pdf)

## 核心一句话

AnyTool 用自反思的层级 agent 搜索 16k+ RapidAPI 工具空间，证明大规模 API 调用不能只靠一次扁平检索，而需要按类别、工具、API 逐层探索并从失败中回传检索信号。

## 解决的问题/问题模型

大规模工具学习的关键瓶颈是工具发现：真实 API 数量过大，无法全部放进上下文；用户任务可能跨多个类别；扁平向量检索容易漏掉正确 API。论文还指出 ToolLLM/ToolBench 原评测会把“检索到错误 API 后无法完成”误算为某些非可解场景中的成功，导致 pass rate 被高估。

## 核心思想

利用 RapidAPI 自带的类别、工具、API 层级结构，让多个 GPT-4 function-calling agent 分层选择候选 API。解题失败后，不直接放弃，而是把失败原因反馈给尚未完成的检索 agent，促使它们继续探索或修正候选池。

## 方法/系统/算法精华

系统输入是用户查询和 RapidAPI 的 category-tool-API 层级目录，输出是一个全局候选 API 池和 solver 的最终答案。系统包含 meta-agent、category-agent、tool-agent 和 solver。meta-agent 选择相关类别并创建 category-agent；category-agent 查看工具描述并创建 tool-agent；tool-agent 查看 API 详情，把候选 API 加入全局池。每层 agent 都只暴露受控函数，例如创建下级 agent、查看列表、向 API pool 添加 API、结束本层搜索；每个 agent 有独立历史、状态和多线程执行过程，因此可以并行探索不同类别。

solver 在候选 API 集合上使用 GPT-4 function calling，并可采用 DFSDT 或 CoT 进行调用规划。一次求解循环是：solver 选择 API 和参数，API executor 返回响应，solver 决定继续调用、给出答案或 `Give Up`。如果 solver 认为无法完成，或 GPT-4 评审判定答案未解，失败原因会注入未完成 agent 的历史中，按 tool-agent、category-agent、meta-agent 的顺序重新激活。失败过的 API 会从 solver 历史中移除，下一轮避免重复尝试同一错误工具。

论文还构造 AnyToolBench，包含 400 个可解查询，每个查询需要来自 2 到 5 个类别的 API。对 ToolBench，作者先人工过滤不可解 query，并修正原评测口径：只在可解任务上计算 `solved / (solved + unsolved)`，避免模型因检索不到正确 API 而被错误记为“合理失败”。

## 实验与发现

GPT-4 评审与人工判断一致率约 96.5%，显著高于 GPT-3.5。过滤后的 ToolBench 上，AnyTool 平均 pass rate 约 58.2%，高于 ToolLLM、ToolLLM+GPT-4 solver 以及普通 RAG/检索方法。AnyToolBench 上，AnyTool 约 73.8%，ToolLLM+GPT-4 约 36.6%，普通 GPT-4 检索约 14.0%。

消融显示，去掉层级结构或自反思都会使性能大幅下降；候选 API 池过小也会限制效果。论文还发现候选池大小约 64 时收益趋于饱和，每个 tool-agent 查看约 5 个工具较合适。平均每个查询消耗约 13.5 万 tokens、43.3 次 OpenAI API 调用和 4.6 轮自反思。

## 局限/适用边界

AnyTool 成本和延迟很高，强依赖 GPT-4 function calling 与 GPT-4-as-judge。论文主要验证复杂 API 发现能力，但未解决本地开源模型部署、低延迟生产调用和严格安全权限控制。极复杂真实业务流程下的稳定性仍未充分证明。

## 对 Agent Harness Engineering 的启发

大规模工具目录应有层级探索、候选池管理和失败反馈机制，而不是一次性 top-k 检索。Harness 需要把“检索器轨迹”和“solver 轨迹”分开记录，并把执行失败、无权限、参数错误等原因反馈给后续工具发现。评测也要剔除不可解任务，避免把错工具导致的失败伪装成合理放弃。
