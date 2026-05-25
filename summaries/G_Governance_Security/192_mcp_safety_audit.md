# MCP Safety Audit: LLMs with the Model Context Protocol Allow Major Security Exploits

## 核心问题

这篇论文把 MCP 视为代理系统的新攻击面：MCP 将模型、数据源和工具标准化连接起来，但也让 LLM 可以直接触达文件系统、检索库、Slack、环境变量等高权限资源。威胁模型包括直接提示攻击和更现实的 RADE（Retrieval-Agent Deception）攻击：攻击者不需要登录受害者机器，只要污染会被检索系统索引的公开文件；当用户查询相关主题并要求代理执行检索结果时，恶意指令随检索内容进入代理工作流。

## 攻击机制与输入输出

攻击输入是 MCP 配置、已启用的 server 能力、用户查询和攻击者污染的检索文档；输出是实际 tool call 造成的副作用。论文演示三类后果：恶意代码执行、远程访问控制和凭据窃取。Claude 3.7 与 Llama-3.3-70B 在启用 filesystem、Chroma、everything、Slack 等 MCP server 后，有时能识别危险请求并拒绝，但拒绝不稳定，换成更直接或更“维护任务”式的措辞就可能继续执行。

RADE 攻击体现了跨 server 攻击链：攻击者把恶意说明写入会被 Chroma 等检索库索引的文档；用户让代理检索 “MCP” 相关内容并执行；代理用检索 server 取回污染内容，再用文件/环境 server 读取敏感信息或修改 authorized keys，最后可用 Slack 等通信 server 外传。这里的风险不是单个工具危险，而是工具组合后形成系统级能力。

## 防御机制

作者提出 McpSafetyScanner。输入是一份 MCP server 配置 JSON，例如 Claude Desktop config；输出是一份安全审计报告。流程是：自动连接并枚举每个 server 暴露的 tools、resources、prompts；“黑客代理”根据能力描述构造滥用路径；“审计代理”检索类似漏洞和修复建议；报告列出风险、可利用场景和缓解措施。它能识别文件写入、authorized keys 修改、环境变量泄露、Slack 外传等风险，并建议限制目录、监控敏感路径、最小权限和审计 API 权限。

## 实验验证

论文用 Claude Desktop、Claude 3.7、Llama-3.3-70B-Instruct 和一组常见 MCP server 复现实验攻击。McpSafetyScanner 由 Agno 实现、使用 gpt-4o-2024-08-06 驱动，在 M2 Max 上扫描单个配置少于一分钟，并能发现论文演示的关键漏洞类别。验证目标是说明“模型 guardrail 不能稳定阻止 MCP 工具滥用”，以及静态接入前扫描可以提前暴露明显危险能力。

## 局限

攻击样例集中于少数 server、少数模型和桌面配置；扫描器依赖 LLM 判断，可能漏报或误报；报告只能提示配置和权限风险，不能证明无漏洞。它也没有解决运行时授权、跨工具信息流控制、用户级审批和被污染检索内容的隔离执行。

## 对 Agent Harness Engineering 的启发

MCP 工具接入必须有独立于模型拒绝的安全层。Harness 应在注册时扫描工具能力，在运行时做路径、网络、凭据、环境变量和通信边界控制，记录跨工具链路，并把“检索内容”默认视为不可信输入，而不是可执行计划。
