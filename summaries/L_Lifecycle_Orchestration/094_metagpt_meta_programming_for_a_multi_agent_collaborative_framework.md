# MetaGPT: Meta Programming for A Multi-Agent Collaborative Framework

## 原 PDF 链接

https://arxiv.org/pdf/2308.00352

## 核心一句话

MetaGPT 把软件公司里的 SOP、角色职责、结构化交付物和可执行反馈嵌入多 Agent 框架，用“文档化流水线”替代自由聊天，显著降低多 Agent 协作中的歧义、信息丢失和代码不可执行问题。

## 解决的问题/系统目标

早期 LLM 多 Agent 框架常通过角色扮演和自由对话合作，但复杂软件任务会因级联幻觉、上下文污染、职责模糊和无效闲聊而失败。MetaGPT 的目标是把真实软件工程工作流中的 Standardized Operating Procedures 转成可执行的 agent 协作协议，让需求分析、系统设计、任务分派、编码和测试形成稳定流水线。

系统面向自动化软件开发：从自然语言需求出发，生成 PRD、系统设计、接口、文件列表、代码和测试，并在运行时通过可执行反馈改进代码。

## 核心思想

MetaGPT 的核心不是“让更多 agent 聊天”，而是让每个 agent 只在明确职责和明确产物格式内行动。Product Manager 产出 PRD，Architect 产出系统设计和接口，Project Manager 分解任务，Engineer 写代码，QA Engineer 写测试。每一次 handoff 都是结构化 artifact，而不是无约束对话。

这种设计把 MAS 编排从 conversation-centric 改为 artifact-centric：Agent 之间主要通过共享消息池中的 PRD、设计文档、流程图、接口定义和测试结果协作。SOP 提供生命周期顺序，结构化输出提供接口契约，可执行反馈提供反思和修复回路。

## 方法/架构/算法精华

MetaGPT 有三组关键机制。第一是角色专业化。每个 agent 有 name、profile、goal、constraints、上下文和可用技能。例如 Product Manager 可用 web search，Engineer 可执行代码。所有 agent 基本遵循 ReAct 式观察、行动、更新。

第二是结构化通信协议。系统使用全局 message pool 让 agent 发布结构化消息，并用 publish-subscribe 机制让 agent 只订阅与自身职责相关的 artifact，避免全量广播造成信息过载。Architect 主要消费 PRD，Engineer 消费设计和任务列表，QA 消费代码和需求。这里的 message 不是普通聊天句子，而是带角色、阶段、内容 schema 和下游用途的交付物；订阅关系把“谁需要读什么”从 prompt 习惯变成运行时过滤规则。

第三是 iterative programming with executable feedback。Engineer 生成初始代码后运行单元测试或执行检查，若失败则读取历史消息、PRD、系统设计和执行错误，进行调试。该循环最多重试 3 次，形成比纯语言 code review 更强的环境反馈闭环。

SOP 的实际数据流是：用户需求 -> PM 写 PRD/用户故事/竞争分析 -> Architect 写系统设计、数据结构、接口和流程图 -> Project Manager 生成任务/文件列表 -> Engineer 按任务写代码 -> QA 生成测试并把错误反馈回工程师。每个阶段的输出都成为下一阶段输入，而不是让所有角色共享一段不断膨胀的会话历史。

## 实验与发现

在 HumanEval 和 MBPP 上，MetaGPT + GPT-4 的 Pass@1 分别达到 85.9% 和 87.7%，高于直接 GPT-4 和多个代码模型/框架基线。加入 executable feedback 后，HumanEval 和 MBPP 的 Pass@1 分别提升 4.2% 和 5.4%。

在作者构造的 SoftwareDev benchmark 上，MetaGPT 的 executability 为 3.75，接近 4 分满分；ChatDev 为 2.25。MetaGPT 虽然 token 用量更高，但生成的总代码行数更多、每行 token 成本更低，人工修复成本从 ChatDev 的 2.5 降到 0.83。

角色消融显示，只有 Engineer 的单 Agent 版本 executability 约为 1.0，逐步加入 Product Manager、Architect、Project Manager 后，最终 4-agent 版本 executability 达到 4.0，人工修复次数下降。说明角色不是装饰性 prompt，而是影响任务拆解和质量的控制结构。

## 局限/适用边界

MetaGPT 仍难覆盖复杂真实应用，尤其 UI、前端、多模态和特定业务场景，因为系统尚未纳入相应 agent 和工具。生成较多代码不等于满足真实生产需求，复杂依赖、交互体验、安全性和维护性仍需要人工审查。

用户侧也有控制问题：如何中断某个 agent 的运行、如何从某个 checkpoint 重新开始、如何局部重跑某个角色，在论文中仍是挑战。系统效果还依赖底层模型能力，GPT-4 明显优于 GPT-3.5 和 DeepSeek Coder 33B。

## 对 Agent Harness Engineering 的启发

MetaGPT 展示了一个强 harness 模式：用 artifact contract 组织 agent，而不是用自由聊天组织 agent。Agent harness 应显式规定每个阶段的输入、输出、订阅关系、完成条件和验证动作。

工程上值得复用的模式包括：全局消息池加角色订阅、结构化中间产物、PRD 到设计到代码的可追溯链路、执行错误回注给生成 agent、以及最多重试次数等预算控制。

对复杂 agent 生命周期而言，SOP 是 harness policy 的一种自然形态。它既限制 agent 行为空间，又保留 LLM 在每个阶段内处理模糊需求的能力。好的编排不是让 agent 更自由，而是让每个自由动作都有明确上下文和交付物。
