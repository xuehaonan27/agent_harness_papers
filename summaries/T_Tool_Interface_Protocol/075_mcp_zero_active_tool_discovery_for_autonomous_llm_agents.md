# MCP-Zero: Active Tool Discovery for Autonomous LLM Agents

- 原 PDF 链接：[https://arxiv.org/pdf/2506.01056](https://arxiv.org/pdf/2506.01056)

## 核心一句话

MCP-Zero 把工具发现变成 agent 可主动发起的能力请求，让模型在执行过程中按需检索 MCP server/tool schema，而不是预先把全部工具描述塞入上下文。

## 解决的问题/问题模型

MCP 生态扩大后，完整注入工具 schema 会迅速耗尽上下文，论文估计工具生态可超过 248k tokens。传统 RAG 式工具检索多依赖用户原始查询，无法处理多步任务中途才显现的工具需求。问题因此变成：agent 如何在不知道全部工具的情况下，主动描述缺失能力，并获得少量相关工具。

## 核心思想

给 LLM 一个结构化的“工具助手请求”动作：当它意识到缺少能力时，输出目标 server 域和 tool 操作意图。外部 MCP-Zero 路由器根据这个请求做层级语义检索，先找 server，再找 server 内部 tool，并把最相关的 schema 返回给模型继续执行。

## 方法/系统/算法精华

模型通过 `<tool_assistant>` 块声明需求，其中 `server` 表示平台、服务或权限域，`tool` 表示操作类型和目标对象。路由器先将 server 字段与 server 原始描述和 LLM 生成的增强摘要分别匹配，取较高相似度筛选候选 server；再在候选 server 的工具列表中按 tool 字段与 tool 描述排名。最终分数为 `(s_server * s_tool) * max(s_server, s_tool)`，鼓励 server 域和 tool 操作都匹配，同时保留某一层特别明确时的召回能力。

一次调用的输入输出是显式的：agent 输出 `<tool_assistant>` 请求；MCP-Zero 返回 `<tool_response>`，其中只注入 top-k tool schema；agent 随后用这些 schema 继续正常 tool calling。若返回工具不足，agent 可以改写请求再次检索；若没有合适工具，也可以回退到参数知识或报告能力缺口。

数据集 MCP-tools 来自官方 MCP repository 的 2025.4.28 tag，论文从 396 个 server 过滤出 308 个高质量 server 和 2,797 个 tools。Qwen2.5-72B 用于抽取 schema、清洗描述并生成 `server_summary`，embedding 使用 `text-embedding-3-large`。这个数据集的总 schema 约 248.1k tokens，单个 GitHub MCP server 的 26 个工具就超过 4,600 tokens，说明全量注入在生态增长后不可扩展。

实验包括 needle-in-haystack 工具选择，以及把 APIBank Level-1 转成工具检索任务。论文还评估单轮、多轮和领域子集，并比较三类输入策略：标准全 schema 注入、基于用户 query 的一次性检索、以及 MCP-Zero 的模型主动请求。评测核心不是 API 执行成功，而是模型能否在近 3k 候选工具中选到正确 schema，同时记录 token 用量。

## 实验与发现

Needle-in-haystack 中，MCP-Zero 的 token 用量接近常数，并在 Claude/Gemini 上提升工具选择稳定性；GPT-4.1 的全 schema baseline 已较强，但成本仍高。在 APIBank 改造任务中，纯查询检索准确率约 65% 到 72%。

完整单轮设置下，Claude-3.5 标准注入约 69.23% 准确率、6,308 tokens，MCP-Zero 达到约 95.19%、111 tokens，token 减少约 98.24%。多轮设置下，标准方法约 60.22%，MCP-Zero 约 90.32%，平均约 159 tokens。论文还发现一个 in-context 示例能显著稳定模型输出工具请求格式。

## 局限/适用边界

论文主要评估工具发现/选择，不等价于端到端任务成功，也没有验证工具执行后的参数正确率、错误恢复和副作用。路由依赖通用 embedding 和 LLM 生成的 server summary，可能受描述质量影响；相似度公式也没有学习到企业内部权限、成本或安全策略。方法还要求模型可靠输出结构化请求，且未深入讨论权限审批、工具安全和恶意 server 风险。

## 对 Agent Harness Engineering 的启发

Agent Harness 应把“请求能力”作为一类显式 action，而不是要求模型在初始 prompt 中看完所有工具。工具 broker 可以维护 server/tool 双层索引，并在轨迹中记录每次能力请求、返回 schema 和后续执行结果。若没有匹配工具，Harness 可把缺口交给工具创建、人工审批或回退策略。
