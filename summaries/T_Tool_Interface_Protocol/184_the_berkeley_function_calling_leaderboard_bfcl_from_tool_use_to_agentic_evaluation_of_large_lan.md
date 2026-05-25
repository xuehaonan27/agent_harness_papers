# The Berkeley Function Calling Leaderboard (BFCL): From Tool Use to Agentic Evaluation of Large Language Models

## 原 PDF 链接
https://openreview.net/pdf?id=2GmDdhBdDk

## 核心一句话
BFCL 把函数调用评测从单轮 API 选择扩展到并行调用、拒调用、多轮状态、记忆、Web/SQL 等 agentic 场景，并用可扩展的 AST 匹配与状态/响应检查支撑大规模 leaderboard。

## 解决的问题/问题模型
函数调用评测难在两点：真实函数执行昂贵且难以规模化，不同模型输出语法和语义变体多；同时真实 agent 不只做单轮调用，还要处理多函数、并行、缺参、无可用函数、跨轮状态和长期记忆。BFCL 建模为给定用户请求、函数 schema 和上下文状态，评估模型是否调用正确函数、填对参数、在不该调用时 abstain，并在多轮中保持状态一致。

## 核心思想
用分层 benchmark 覆盖从“函数调用语法”到“agent 状态管理”的连续能力谱：single-turn/crowd-sourced 测 schema 对齐，multi-turn 测状态更新和调用轨迹，agentic 测 Web search、memory、SQL 等长链任务。对可结构化函数调用，用 AST substring matching 作为执行评测的可扩展代理。

## 方法/系统/算法精华
- 数据由四部分组成：single-turn、crowd-sourced、multi-turn、agentic；总评测集包含 5,551 个 question-function-answer 对，crowd-sourced 部分来自数万真实用户函数调用查询的筛选。
- single-turn 覆盖 simple、multiple、parallel、parallel multiple、irrelevance 五类，支持 Python、Java、JavaScript、REST API、SQL 等形式。
- AST 评测解析模型输出的函数名和参数，函数名必须匹配，参数值允许在预定义等价集合内匹配；并行调用不强制顺序。
- multi-turn 采用 state-based + response-based 双检查：最终环境状态要正确，读操作或中间依赖也要通过响应路径证明模型确实调用了必要函数。
- agentic 子集包括 Web search/fetch、memory、SQL，并用严格 answer-field exact match 评估最终答案。
- 用 perplexity 和 character-level NLL 比较 single-turn 与新 crowd-sourced 数据，诊断静态 benchmark 可能的过拟合或污染。

## 实验与发现
- 表 1 中 gpt-4o-2024-11-20 Prompt overall 66.4，FC 模式 65.8，是最强组之一；GPT-4-turbo FC 为 60.9，o1 Prompt 为 59.1。
- 领先模型在单轮和 crowdsourced 上通常很强，例如 gpt-4o Prompt 的 single-turn multiple/parallel 可到 95.5/94.0，但 multi-turn 和 agentic 明显掉分。
- memory 是突出短板：论文指出即使 benchmark leader openai o1-2024-12-17 FC 在 memory 类也只有 12% accuracy；gpt-4o Prompt memory 为 6.0。
- FC 模式并不总优于 prompting：某些模型 FC 模式对 parallel/parallel multiple 支持退化，论文观察到旗舰模型有时移除或弱化并行函数调用能力。
- 多轮错误分析显示最常见失败是未理解环境状态，其次是误解用户请求，再其次是函数文档理解错误。
- crowd-sourced 对污染检测有用：多数开源模型在 crowdsourced 上 perplexity/Char-NLL 没有异常恶化，而 Salesforce xLAM-7B 在 crowd-sourced 上显著退化，暴露静态集过拟合风险。

## 局限/适用边界
AST 匹配是执行语义的代理，无法覆盖所有副作用、外部服务状态和语义等价变体。严格 exact match 可能低估合理答案。crowd-sourced 数据虽更真实，但仍需 schema 化和过滤。agentic 任务仍是受控环境，不能完全代表开放 Web 和真实应用权限系统。

## 对 Agent Harness Engineering 的启发
Harness 评测不能只测单次 tool call，必须覆盖 abstain、并行、缺参、无可用工具、多轮状态和记忆。每轮后应保存可比较的环境状态，并把“最终状态正确”和“调用路径可信”分开。线上 leaderboard 还应维护真实用户查询切片，用 PPL/Char-NLL 或相似方法监控 benchmark 泄漏和过拟合。
