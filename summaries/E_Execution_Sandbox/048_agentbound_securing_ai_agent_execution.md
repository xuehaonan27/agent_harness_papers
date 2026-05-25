# AgentBound: Securing Execution Boundaries of AI Agents

**原 PDF 链接**：[papers/E_Execution_Sandbox/048_securing_ai_agent_execution.pdf](../../papers/E_Execution_Sandbox/048_securing_ai_agent_execution.pdf)

## 核心一句话

AgentBound 为 MCP server 引入类似 Android 权限模型的声明式能力清单和运行时沙箱，把 agent 工具从“默认全信任”改为“最小权限、可执行边界”。

## 解决的问题

MCP 已成为 agent 连接外部工具、资源和环境的事实协议，但 MCP server 通常以宿主机权限原生运行。恶意或被污染的 server 可以读文件、访问网络、执行命令、窃取密钥，且 prompt injection、tool poisoning、rug pull、puppet attack 等攻击能诱导 LLM 调用这些危险能力。仅靠 LLM guardrail 或静态扫描不足以约束真实系统资源访问。

## 核心思想

把 MCP server 作为安全执行边界：server 必须声明所需通用能力，运行时再由用户或 agent 系统把通用能力细化为具体权限；沙箱默认拒绝一切未声明/未授权资源访问。

## 方法/系统/算法精华

AgentBound 包含 AgentManifest 与 AgentBox。AgentManifest 是 JSON manifest，输入是 MCP server 的用途描述和所需通用能力，输出是可审计的能力声明；能力体系覆盖文件读/写/删、环境变量读写、命令执行、进程操作、网络 client/server、蓝牙、相机、麦克风、屏幕、位置、通知、剪贴板等。能力体系从 agent 用例、Android 权限和 macOS TCC 模型归纳而来。运行时还要把通用能力实例化为具体权限，例如只挂载某个目录、只允许访问某个 API host、只注入某些环境变量。AgentManifestGen 用两阶段 LLM pipeline 读取 MCP server 代码和文档，生成中间 manifest 并合并。AgentBox 用容器封装每个 MCP server，利用 bind mounts、iptables/network allowlist、环境变量白名单、进程隔离等机制执行 manifest 与用户授权后的具体 runtime permission；MCP 协议和 server 代码本身不需要修改。

## 实验与发现

作者从 PulseMCP 选取最受欢迎的 300 个 server，实际下载 296 个。自动 manifest 在开发者 GitHub issue 反馈中达到 80.9% accuracy/precision、100% recall；人工细粒度对比 48 个 server 时准确率 96.5%、precision 0.94、recall 0.96。安全评测分三组：手写恶意 SSH key 外传 server、4 个真实 MCP server 改造/已知恶意案例、10 个 Damn Vulnerable MCP Server 挑战。AgentBox 能阻止越界读 SSH key、非法网络外传、API host 被改到恶意地址、文件/ shell 资源攻击等 9 类系统资源越界攻击；但不能阻止仍在授权边界内的语义攻击，如 puppet attack 改变转账参数，或 SQL 注入通过被允许的数据库接口发生。性能上，容器启动带来约 150-400ms 级额外延迟，运行期操作平均开销 macOS 约 0.6ms、Debian 约 0.29ms，适合长会话复用 MCP server。

## 局限/适用边界

AgentBound 保护的是系统资源边界，不解决所有 LLM 语义层攻击。如果 manifest 过宽、用户授权过宽，攻击仍可在边界内发生。它也依赖容器隔离质量，对复杂 UI 权限、动态数据权限、企业身份继承等仍需后续机制。

## 对 Agent Harness Engineering 的启发

Agent harness 中的每个工具都应带 manifest，并在启动时由 harness 细化为具体目录、域名、环境变量和命令权限。工具调用日志、安全审计和权限审批应围绕能力清单展开，而不是围绕自然语言工具描述。最小权限边界必须落在工具进程和 OS 资源层；模型提示词只能作为补充，不应承担安全隔离职责。
