# ReAct: Synergizing Reasoning and Acting in Language Models

## 原 PDF 链接

https://arxiv.org/pdf/2210.03629

## 核心一句话

ReAct 将 reasoning trace 与 external action 交替放入同一任务轨迹，使 LLM 能一边规划、追踪和修正，一边通过工具/环境获取新信息，是现代 agent task loop 的基础范式之一。

## 解决的问题/系统目标

论文针对两个割裂问题：Chain-of-Thought 能推理但缺少外部 grounding，容易幻觉和错误传播；action-only agent 能与环境交互，但缺少高层计划、状态追踪和异常处理。

ReAct 的目标是把“思考”和“行动”放入同一个闭环，让模型既能用语言维护任务状态、拆解目标、决定下一步，也能通过搜索、浏览、环境动作获取新观察，再据此更新后续决策。

## 核心思想

ReAct 把 agent 的动作空间从环境动作 `A` 扩展为 `A ∪ L`，其中 `L` 是语言空间。语言动作即 thought/reasoning trace，不改变外部环境，但会进入上下文，帮助未来动作决策。

thought 可以承担多种职责：分解任务、形成计划、抽取观察中的关键信息、注入常识、追踪进度、处理异常、改写搜索查询、合成最终答案。

在知识问答任务中，ReAct 通常采用密集的 Thought-Action-Observation 交替；在长程决策任务中，thought 更稀疏，只在需要计划和状态更新时出现。

## 方法/架构/算法精华

论文主要使用 frozen PaLM-540B few-shot prompting。每个 in-context example 是人工编写的轨迹，包含 thought、action 和 environment observation。

知识密集任务使用一个简单 Wikipedia API：

- `search[entity]`：返回对应页面前几句，找不到则返回相似实体。
- `lookup[string]`：在当前页面模拟查找字符串。
- `finish[answer]`：提交最终答案。

决策任务包括 ALFWorld 和 WebShop。ALFWorld 中 agent 通过文本动作在模拟家庭环境里寻找、拿取、放置物体；WebShop 中 agent 在购物网站环境里搜索、选择商品属性并购买。

论文还提出 ReAct 与 CoT-SC 结合的启发式：当 ReAct 在步数内失败时回退到 CoT-SC，或当 CoT-SC 多样本投票不自信时切换到 ReAct，以结合模型内部知识和外部检索知识。

## 实验与发现

HotpotQA/Fever 上，ReAct 稳定优于 Act-only。Fever 中 ReAct 准确率 60.9，高于 CoT 的 56.3 和 Act 的 58.9；HotpotQA 中 ReAct EM 27.4，低于 CoT 的 29.4，但更少幻觉、更可追踪。

ReAct + CoT-SC 效果最好：HotpotQA 上 ReAct -> CoT-SC 达到 35.1 EM；Fever 上 CoT-SC -> ReAct 达到 64.6 accuracy。人工分析显示，CoT 的主要失败来自幻觉，而 ReAct 的失败更多来自搜索无结果或推理循环。

微调实验显示，用 3,000 条正确 ReAct 轨迹微调较小 PaLM 模型后，ReAct 成为 Standard、CoT、Act、ReAct 四种方法中最强；PaLM-62B fine-tuned ReAct 超过 540B prompting 方法，说明“学会如何查询和行动”比记忆更多事实更可泛化。

ALFWorld 上，最佳 ReAct 平均成功率 71%，高于 Act 的 45% 和 BUTLER 的 37%。WebShop 上，ReAct score/success rate 为 66.6/40.0，高于 Act 的 62.3/30.1，也高于 IL+RL 的 62.4/28.7，但仍低于人类专家 82.1/59.6。

论文还展示了 human-in-the-loop thought editing：人类只需修改少量 thought，就能改变后续行为并让失败轨迹成功。这说明可见的 reasoning/action 轨迹有利于诊断和控制。

## 局限/适用边界

ReAct 依赖高质量示例轨迹。复杂动作空间需要更多 demonstration，而上下文长度会限制 in-context learning。人工标注 thought/action 轨迹成本也较高。

ReAct 在搜索失败、重复生成上一步 thought/action、陷入循环时表现较差。外部 API 过弱或 observation 不充分，会直接影响推理质量。

安全上，一旦 action space 连接真实网页、文件系统、代码执行或物理环境，就可能产生有害操作。论文实验刻意限制在 Wikipedia、WebShop benchmark 和文本环境中，真实部署需要权限、确认、沙箱和审计。

此外，现代部署中未必应暴露完整原始 chain-of-thought；更工程化的做法是保留可审计的计划、证据、动作理由摘要和工具调用轨迹。

## 对 Agent Harness Engineering 的启发

ReAct 给出了 agent harness 的基本任务回路：state/context -> thought or plan -> action -> observation -> updated state。OpenHands、SWE-agent 等软件工程 agent 都可以看作在这个回路上加入更强 ACI、runtime 和事件管理。

对软件工程 agent，thought 不应只是自由文本，而应与任务生命周期绑定：定位假设、待验证计划、测试结果解释、下一步补丁策略、失败恢复摘要。这些可以进入 event stream，供 UI、debugger、reviewer 和后续模型读取。

ReAct 也强调 action 与 observation 的契约。工具不是一次性函数调用，而是 agent 持续建模世界的接口；因此 observation 必须足够短、准确、可用于更新计划。

在可组合 harness 中，ReAct 适合作为控制策略层，ACI 负责定义高质量动作，runtime 负责安全执行，event-sourced state 负责持久化轨迹，aggregator/reviewer 负责跨轮总结和纠偏。
