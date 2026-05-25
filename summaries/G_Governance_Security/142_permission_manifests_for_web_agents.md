# 142 Permission Manifests for Web Agents

## 核心问题

论文提出面向网页 agent 的 `agent-permissions.json`。传统 `robots.txt` 主要约束爬虫读取，无法表达 agent 能否点击按钮、提交表单、播放媒体、创建内容或触发交易。随着 LLM web agent 能代表用户浏览和操作网站，站点需要一种低摩擦、可机器读取的方式声明允许哪些交互，而不是只能依赖封禁、验证码或临时 UI 防护。

## 机制与流程

manifest 可放在 `/.well-known/agent-permissions.json`，也可由页面 `<link rel="agent-permissions">` 指定覆盖。输入是网站运营者对页面元素、动作和结构化接口的交互偏好；输出是一份可被浏览器、agent runtime 或爬行库解析的 JSON manifest。JSON 包含必需的 metadata、resource_rules，以及可选的 action_guidelines 和 api。resource_rules 是较可执行的规则：指定动作 verb、CSS selector、allowed 标志和 modifier，例如 rate limit、human-in-the-loop、并发限制、时间窗口。action_guidelines 用 RFC-2119 风格的 MUST/MUST NOT/SHOULD 描述高层行为，例如账号名后缀或禁止给非管理员发私信。api 字段可声明 OpenAPI、MCP、A2A 等接口，鼓励 agent 优先走结构化 API 而不是 DOM 操作。

## 发现与定位

论文不是实证安全防御，而是协议提案。它明确区分自身与 `llms.txt`、AIPref、TDMRep、`ai.txt`、MCP/A2A/OpenAPI 和付费爬取协议：这些方案关注阅读、内容使用、接口或商业规则，permission manifest 关注网页交互权限。作者也刻意把强制执行留给浏览器、agent runtime 或平台。

## 局限

manifest 是自愿协议，恶意 agent 可忽略；自然语言 guidelines 不易确定性执行；manifest 本身也可能成为提示注入载体。规则维护成本、跨站一致性和冲突处理仍需生态实践。

## 对 Agent Harness Engineering 的启发

Web agent harness 应自动发现 manifest，并把 resource_rules 编译到浏览器驱动层做确定性拦截，而不是只把规则塞给模型读。自然语言 guidelines 应进入隔离的 policy channel，并被视为站点声明而非用户授权。对可用 API 的页面，应优先调用结构化接口，并记录每次规则命中、人工确认和违规拦截。
