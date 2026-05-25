# AgentLens: Visual Analysis for Agent Behaviors in LLM-based Autonomous Systems

**原 PDF 链接**：[138_agentlens_visual_analysis_for_agent_behaviors_in_llm_based_autonomous_systems.pdf](../../papers/O_Observability_Operations/138_agentlens_visual_analysis_for_agent_behaviors_in_llm_based_autonomous_systems.pdf)

## 核心一句话

AgentLens 是面向 LLM agent 行为分析的可视化系统，把长轨迹日志组织成可浏览、可归因、可回放的层次结构。

## 解决的问题

Agent 任务轨迹包含大量推理、动作、工具调用、网页状态和环境反馈。开发者需要理解失败原因，但原始日志冗长、低层、时间跨度长，难以快速定位关键转折点和错误传播链。

## 核心思想

论文将行为轨迹从“事件流”提升为“行为结构”。系统自动总结轨迹片段，提炼 agent 意图、动作结果和原因线索，并在可视化界面中把宏观任务进展与微观事件细节连接起来。

## 方法/系统/算法精华

AgentLens 的输入是 LLM-based autonomous system 的原始事件日志，包括每个时间点的 agent 状态、位置、perceive/think/act 任务、环境操作、记忆操作、会话和 LLM invocation 上下文；输出是层次化行为结构、摘要、因果线索和可交互可视化。处理流水线先把 raw events 组织成 behavior，再用外部 LLM 为每个时间点生成一句行为描述和 emoji 标记；随后用 1536 维 text embedding 表示行为序列，并用窗口式 change point detection 按 cosine discrepancy 切分时间线；最后通过显式日志依赖和隐式相似/记忆线索做 cause tracing。界面包含三类核心视图：Outline View 展示多 agent 时间线、阶段、关键词搜索和交互模式；Agent View 展示某个 agent 的角色、计划、细粒度任务、操作和因果链；Monitor View 回放环境状态，使用户能把文本日志与实际场景变化对齐。

## 实验与发现

用户研究包含 14 名参与者，对比 baseline 是带地图回放、当前事件文本和完整日志文本的传统 LLMAS 可视化。评估任务分为单 agent 查询、多 agent 交互查询、行为原因分析，以及更复杂的 topic propagation、agent congregation、unexpected behavior 识别。AgentLens 在 T1/T2 单 agent 任务不降准确率的同时分别减少约 33% 和 50% 时间；T3/T4 多 agent 任务减少约 78.3% 和 53.2% 时间；T6 行为原因分析减少约 71.6% 时间。在 T7-T9 emergent phenomena 任务上，baseline 参与者 0/14 完成，而 AgentLens 分别有 9/14、9/14、8/14 完成。SUS 平均分为 67.5，说明系统有效但仍有可用性提升空间。

## 局限/适用边界

系统依赖日志完整性、事件结构化质量和 LLM 摘要可信度。对于极长任务或 agent 数量增加的场景，Outline View 线条交叉、视觉折叠、摘要可解释性和跨视图导航仍是挑战。论文也指出时间线切分粒度、cause trace 相似度阈值等设置是预配置的，迁移到其他 agent 框架需要适配事件 schema 和 Monitor View 快照来源。

## 对 Agent Harness Engineering 的启发

生产 harness 需要内置轨迹浏览器，而不是只导出 JSON。好的调试界面应同时支持时间线、因果链、agent 视角、工具视角和环境回放。尤其在 Web/GUI agent 中，文本动作必须和屏幕状态绑定，否则失败分析会停留在猜测层面。
