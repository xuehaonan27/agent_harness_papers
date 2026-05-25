# MemGPT: Towards LLMs as Operating Systems

- 原 PDF：[`papers/C_Context_Memory/178_memgpt_towards_llms_as_operating_systems.pdf`](../../papers/C_Context_Memory/178_memgpt_towards_llms_as_operating_systems.pdf)

## 核心一句话

MemGPT 把 LLM 上下文窗口视为有限主存，用类似操作系统虚拟内存的层级记忆、分页、函数调用和事件控制流，让固定上下文模型获得“近似无限上下文”的使用方式。

## 解决的问题

固定上下文窗口限制长对话和长文档分析。直接扩大窗口成本高，而且长上下文模型也未必能有效使用中间信息。常规 RAG 往往由外部系统决定检索，而不是让 agent 自主决定何时保存、何时检索、何时继续多步查询。

## 核心思想

MemGPT 将 prompt tokens 视为 main context，将数据库等外部存储视为 external context。LLM 通过函数调用自己管理记忆：把重要信息写入工作记忆或归档存储，在需要时搜索 recall/archival storage，并通过 heartbeat 链式调用完成多步检索后再回复用户。

## 方法/算法精华

main context 分为三段：只读 system instructions、可写 working context、FIFO queue。working context 保存用户偏好、persona、长期关键事实；FIFO queue 保存近期消息、系统消息和函数调用结果；队首还有被逐出消息的递归摘要。

外部上下文分成两类存储。recall storage 保存被逐出的对话消息，适合按时间和语义回查过去交互；archival storage 保存更大的文档或长期知识，论文实现用 PostgreSQL/向量搜索返回分页结果。LLM 并不是直接读取数据库，而是通过受控函数如 `recall_storage.search(...)`、`archival_storage.search(query, page=...)`、`working_context.replace(...)` 把外部片段搬回 main context。

queue manager 负责追加消息、写 recall storage、监控上下文压力。达到 warning token count 时插入 memory pressure 系统警告，让 LLM 先保存重要信息；达到 flush token count 时逐出部分 FIFO 消息，并更新递归摘要。function executor 解析 LLM 输出的函数调用，执行读写、搜索、分页，并把结果或错误反馈给模型。控制流由事件触发：用户消息、系统警告、定时事件和文件上传等都能启动推理；函数可通过 `request_heartbeat=true` 请求继续推理，实现多步检索。

这个机制的关键输入/输出是可复现的：输入是当前 main context、事件类型和可调用函数 schema；输出要么是面向用户的消息，要么是函数调用及参数。函数结果以系统消息形式回灌，如果发生参数错误、越界分页或无结果，也作为 observation 回传，由模型决定改写查询、翻页、写入记忆或结束。

## 实验与发现

对话实验基于 Multi-Session Chat 扩展数据。Deep Memory Retrieval 任务要求回答过去 1-5 个 session 中的窄答案问题。MemGPT 显著优于固定上下文基线：GPT-4 + MemGPT 准确率约 92.5%，GPT-4 基线约 32.1%；GPT-4 Turbo + MemGPT 约 93.4%。Conversation opener 任务中，MemGPT 能利用长期 persona 生成更个性化开场。

文档实验包括多文档 QA 和 nested key-value retrieval。MemGPT 通过归档存储分页搜索，不受一次 prompt 可放入文档数量限制；固定上下文方法随着文档截断会丢失证据。nested KV 中，普通 GPT-4/GPT-4 Turbo 随嵌套层数增加迅速下降，到 3 层附近失败，而 MemGPT + GPT-4 能持续通过多次函数查询完成多跳查找。

## 局限/适用边界

MemGPT 依赖底层模型的函数调用可靠性；GPT-3.5 版本表现明显弱于 GPT-4。自主记忆管理会引入额外 LLM 调用、检索开销和失败模式，例如过早停止分页、错误写入 working context、或函数参数解析失败。系统设计偏框架性，具体淘汰策略、重要性判断和数据库索引仍需工程调优。

## 对 Agent Harness Engineering 的启发

Harness 可以借鉴“LLM OS”模型：把上下文窗口当稀缺主存，而不是日志容器。需要明确 memory pressure 事件、工作记忆容量、归档存储 API、分页检索、函数链路和错误回传。长任务 agent 应允许模型在回答前执行多次受控检索和上下文编辑，但每次操作都要可审计、可限额、可回滚。MemGPT 也提示我们：记忆不是单个向量库，而是一套控制流与存储层级。
