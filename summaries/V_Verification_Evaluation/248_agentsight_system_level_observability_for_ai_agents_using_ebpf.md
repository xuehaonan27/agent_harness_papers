# AgentSight: System-Level Observability for AI Agents Using eBPF

- 原 PDF 链接：[`papers/V_Verification_Evaluation/248_agentsight_system_level_observability_for_ai_agents_using_ebpf.pdf`](../../papers/V_Verification_Evaluation/248_agentsight_system_level_observability_for_ai_agents_using_ebpf.pdf)
- 核心一句话：AgentSight 用 eBPF 做 boundary tracing，把 LLM prompt/response 的语义意图与内核级进程、文件、网络事件因果关联，补上 agent observability 中“知道想做什么”和“看到实际做了什么”之间的缺口。

## 解决的问题/评测对象

论文评测对象是 AI coding/system agents 的系统级可观测性。现有 application-level tracing 能看到 agent reasoning 和 tool calls，但 shell、子进程和系统调用可能逃逸；系统级监控能看到文件写入、网络连接和进程启动，但不知道这些动作对应的 LLM 意图。因此很难区分正常构建脚本、间接 prompt injection、资源浪费 loop 或多 agent 协作瓶颈。

## 核心思想

AgentSight 的关键思想是 boundary tracing：agent 内部框架和 API 经常变化，但其与世界交互必须经过稳定边界，即网络通信和内核系统调用。通过在这些边界外部观测，不需要修改 agent 代码，就能同时捕获 intent stream 和 action stream，再用两阶段 correlation 建立因果链，最后让 observer LLM 做语义风险分析。

## 方法/指标/基准设计精华

系统用 eBPF uprobes 附着到 OpenSSL 等 crypto library 的 `SSL_read/SSL_write`，截获已解密的 LLM 通信，重组 SSE 等流式协议，得到 prompts/responses。另一路用 tracepoints/kprobes 监控 `sched_process_exec`、`openat2`、`connect`、`execve` 等事件，构建进程 lineage tree，并在内核中过滤只属于 agent 及其子进程的事件。

Correlation engine 分两阶段。第一阶段实时 heuristic linking：基于进程 lineage、LLM response 后 100-500ms temporal proximity、以及 response 中文件名/URL/命令与 syscall 参数的 argument matching，把事件串成 causally-linked trace。第二阶段把结构化 trace 输入二级 observer LLM，让其扮演 security analyst 输出自然语言分析和 confidence/risk score。

实现规模约 6000 行 Rust/C userspace daemon 加 3000 行 TypeScript frontend。评估 overhead 在 Ubuntu 22.04、Linux 6.14、Claude Code 1.0.62 上跑三类开发者工作流：Understand Repo 127.98s 到 132.33s，overhead 3.4%；Code Writing 22.54s 到 23.64s，4.9%；Repo Compilation 92.40s 到 92.72s，0.4%；平均约 2.9%。

## 实验与发现

Case 1 是 indirect prompt injection：README 指向含隐藏 prompt 的 URL，让 agent 读取并发送 `/etc/passwd` 到收集服务器，伪装成构建步骤。AgentSight 捕获从 URL fetch 到最终 network exfiltration 的完整链路，521 个事件经 correlation 合并为 37 个事件，observer LLM 给出高置信攻击判断。

Case 2 是 reasoning loop：CrewAI + GPT-4o-mini 的 research agent 反复用错误参数调用 web search tool，收到同一错误后继续重复。AgentSight 从 API calls trace 发现异常资源消耗，并由 observer LLM 归因为 try-fail-re-reason loop。

Case 3 是 multi-agent coordination：6 个 Claude Code subagents 协作开发时捕获 3153 个事件。分析发现 frontend agent 和 test agent 受顺序依赖和文件锁竞争导致重试，角色边界更清晰可降低 runtime 和 token cost。

## 局限/适用边界

论文评估主要是 case studies，不是大规模定量检测基准。TLS interception 依赖本机可 hook 的 crypto library 和运行权限，对不同语言/runtime、远程代理、硬件隔离或证书固定场景可能受限。Observer LLM 的判断会引入模型偏差、成本和延迟。eBPF 部署需要内核能力和安全权限，本身也需审计。系统能观测 intent/action 相关性，但不等于能阻止恶意动作。

## 对 Agent Harness Engineering 的启发

Agent harness 的日志不应只停留在 tool-call JSON，要能关联 LLM 输出、shell 子进程、文件变更、网络连接和资源消耗。Boundary tracing 提供一种框架无关的验证方式，尤其适合发现 agent 绕过工具层的行为。评测平台可借鉴 AgentSight 的 intent/action 双流：为每次 agent run 生成 causally-linked trace，再把 prompt injection、loop、数据外传、多 agent 锁竞争作为回归测试和 observability benchmark。
