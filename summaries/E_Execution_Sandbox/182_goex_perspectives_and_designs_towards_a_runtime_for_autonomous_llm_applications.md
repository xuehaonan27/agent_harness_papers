# GoEx: Perspectives and Designs Towards a Runtime for Autonomous LLM Applications

- 原 PDF 链接：`papers/E_Execution_Sandbox/182_goex_perspectives_and_designs_towards_a_runtime_for_autonomous_llm_applications.pdf`
- 核心一句话：GoEx 主张不要只靠“执行前人工审查”来约束 LLM agent，而要把动作放进可撤销、可限损、可提交/回滚的运行时里做事后验证。

## 解决的问题

LLM 正从聊天机器人变成能调用 API、修改数据库、读写文件的自治应用组件。用户逐条审核代码、函数调用或工具动作很困难，尤其在微服务链式调用和延迟反馈场景中，很多错误只有执行后才看得见。单纯把 LLM 隔离在容器里也不够，因为用户往往需要它真实修改自己的邮件、数据库或文件系统状态。

## 核心思想

论文提出 post-facto validation：让系统先在受控边界内执行动作，再让用户验证执行后的结果，而不是要求用户理解所有中间代码。为了让这种模式可接受，运行时必须提供两类语义：可逆动作的 undo/rollback，不可逆动作的 damage confinement，也就是把最坏影响限制在用户可承受范围内。

## 方法/系统/算法精华

GoEx 是 Gorilla Execution Engine 的原型。输入是用户目标、LLM 生成的工具/API/数据库/文件操作、以及运行时可用的凭据和状态；输出不是立即永久提交的副作用，而是一个可供用户检查的执行后状态，以及 commit 或 undo 的选择。它把 LLM 生成的动作统一纳入运行时执行，并针对 REST API、数据库、文件系统分别实现安全语义。REST 场景中，GoEx 管理 OAuth/API key，通过 Secret Intelligent Vault 只取所需凭据，并支持由开发者预定义或由 LLM 生成 action/undo-action 对；undo 对会先在隔离容器或副本状态里测试。数据库场景利用事务或反向操作：事务路径保持未提交事务直到用户批准，rollback 直接恢复；反向操作路径为 MongoDB 等非事务场景生成补偿操作，灵活但需额外验证。文件系统场景用 Git/Git LFS 版本化目录，也可在容器副本中测试 action 与 undo 是否抵消。对不可逆操作，GoEx 用粗粒度权限、服务级凭据选择和 blast-radius 预算限制影响面。

## 实验与发现

论文更偏系统设计与立场阐述，不是大规模 benchmark。它展示了在 Slack/REST、数据库和文件操作中的运行时流程：凭据不直接交给不可信 LLM；执行发生在隔离容器或可回滚状态中；用户只需要检查最终产物，如邮件草稿、数据库变更或文件 diff，再选择 commit 或 undo；反向动作可通过 reversion set、LLM 生成和沙箱测试组合得到。作者还讨论了 LLM-friendly API：未来 API 应提供 dry-run、事务 ID、可组合性描述、会话上下文和回滚钩子，让运行时能把一串跨服务调用归属到同一个可审计事务。

## 局限/适用边界

GoEx 的保证取决于底层应用是否支持撤销、事务或可复制状态。发送邮件、支付、外部服务调用等动作无法简单回滚，只能限损。当前权限映射和服务识别较粗糙，部分 undo 仍依赖 LLM 生成，不能给强形式化保证。大目录 Git 版本化也有空间和性能成本。

## 对 Agent Harness Engineering 的启发

Harness 不应只关心“工具调用是否成功”，还要把每次 tool call 设计成 transaction：prepare、execute、verify、commit/rollback。工具 schema 中应显式声明 side effect、undo handler、dry-run 能力、凭据范围和 irreversible 标记。对外部 API，限损比隔离更重要；对文件和数据库，本地版本化、事务和结果验证应成为 agent runtime 的基础设施。
