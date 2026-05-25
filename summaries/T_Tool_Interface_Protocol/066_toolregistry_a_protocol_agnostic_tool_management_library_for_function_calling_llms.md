# ToolRegistry: A Protocol-Agnostic Tool Management Library for Function-Calling LLMs

- 原 PDF 链接：[https://arxiv.org/pdf/2507.10593](https://arxiv.org/pdf/2507.10593)

## 核心一句话

ToolRegistry 提供一个协议无关的工具管理层，把 Python 函数、类方法、MCP、OpenAPI、LangChain 等工具统一成可注册、可执行、可转换为 LLM function calling schema 的对象。

## 解决的问题/问题模型

函数调用式 LLM 应用面临四类碎片化：工具来源协议不同，schema 手写成本高；同步、异步和并发执行模型不一致；不同模型供应商对 tool call 消息格式要求不同；运行时缺少启停、隔离、审计和管理能力。论文要解决的是：如何在不引入重型 agent framework 的情况下，为 function-calling LLM 提供统一工具注册和执行基础设施。

## 核心思想

把工具抽象成协议无关的 `Tool` 对象，并围绕它构建注册、适配、执行和 API 兼容层。工具的来源可以不同，但在 Agent Harness 内部应有统一 schema、统一调用格式、统一生命周期事件和统一执行结果恢复方式。

## 方法/系统/算法精华

系统分为三个包：`toolregistry` 核心库，负责 Tool 模型、注册表、schema 生成、执行器和 API 兼容；`toolregistry-server` 提供 MCP/OpenAPI 适配、路由表、CLI、鉴权和运行时管理；`toolregistry-hub` 提供常用工具集合，如计算器、搜索、时间、单位转换、文件系统和 Docker/JSONC 工具。

核心层包括工具管理、注册与集成、执行引擎、API 兼容四部分。Tool 抽象基于 Pydantic，包含唯一名称、描述、参数 schema、底层 callable、命名空间和 metadata；`from_function()` 通过函数签名、类型注解和 docstring 自动生成 schema，`get_json_schema()` 再转换为目标供应商格式。注册表内部维护 `_tools`、子 registry 和 executor，支持按名称取 Tool、直接取 callable、命名空间合并/拆分/裁剪、启用/禁用工具，并对注册、注销、启用、禁用、刷新等事件发出通知，供 server/admin panel 同步状态。

适配器覆盖原生 Python 函数、类方法、MCP、OpenAPI 3.0/3.1 和 LangChain。MCP client 基于官方 Python SDK，并覆盖 stdio、SSE、streamable HTTP 等多种 transport，以便同一 registry 同时接本地进程、远程 HTTP 服务和 MCP server。执行器支持线程池、进程池、同步/异步桥接，并可用 cloudpickle 处理更复杂的可序列化对象。API 兼容层负责把内部工具 schema 转为 OpenAI Chat/Responses 等 function calling 格式，解析模型输出的 tool call，执行后再恢复为供应商要求的 tool message。

## 实验与发现

并发 100 次调用的局域网实验中，原生函数和类工具在线程池下吞吐更高，OpenAPI 与 MCP SSE 在进程池下表现更好。论文还用同一服务对比 FastAPI/OpenAPI 和 FastMCP SSE，指出 SSE 模式下 MCP 只有 OpenAPI 约三分之一吞吐，主要来自更复杂的初始化和连接过程。论文报告所有测试成功率为 100%，并展示线程/进程后端应按工具类型选择，而不是固定一种并发模型。

代码量对比显示，ToolRegistry 对原生函数、OpenAPI、MCP 和多协议集成可减少约 79% 到 86% 的胶水代码。案例覆盖多协议计算器、LangChain 工具迁移、企业 API 和研究工作流。

## 局限/适用边界

系统主要围绕 OpenAI 风格 function calling 兼容，Anthropic、Google 等原生格式覆盖有限。论文也承认尚缺输出 schema 校验、复杂错误恢复、级联故障处理和超大规模注册表的深入评测。某些闭包或外部资源对象仍可能无法可靠序列化。

## 对 Agent Harness Engineering 的启发

Harness 应把工具协议适配和 agent 推理循环解耦：agent 只看规范化 schema 和结果，MCP/OpenAPI/Python/LangChain 都在注册层处理。工具注册表需要启用/禁用原因、事件日志、命名空间和执行后端策略。对于生产系统，统一 registry 比在每条 agent chain 里临时拼 schema 更可维护。
