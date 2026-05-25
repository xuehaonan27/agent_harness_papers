# ChatDev: Communicative Agents for Software Development

## 原 PDF 链接

https://arxiv.org/pdf/2307.07924

## 核心一句话

ChatDev 把软件开发生命周期改造成由多个 LLM 角色沿 chat chain 顺序协作的虚拟软件公司，并通过 communicative dehallucination 让 agent 主动请求澄清和多轮修复，从而提升软件完整性、可执行性和需求一致性。

## 解决的问题/系统目标

软件开发需要需求、设计、编码、测试等多阶段协作。传统深度学习方法往往只优化其中某个阶段，导致阶段之间模型、数据和接口不一致。ChatDev 的目标是用自然语言和程序语言作为统一通信媒介，让 LLM agent 扮演 CEO、CTO、Programmer、Reviewer、Tester 等角色，自动完成从需求到代码和文档的流程。

同时，论文特别关注 coding hallucination：代码不完整、不可执行、不符合需求、缺依赖或实现细节缺失。ChatDev 希望通过多轮沟通和调试减少这些问题。

## 核心思想

ChatDev 的核心是 chat chain：把开发流程切成顺序阶段和子任务，每个子任务由一对 agent 以 instructor/assistant 形式对话，直到达成共识并抽取该阶段 solution，再把 solution 作为长期记忆传给下一阶段。

它采用“窄双人对话 + 顺序流水线”而不是复杂多方拓扑。这样降低共识难度，也让每个阶段的中间产物可检查。自然语言用于需求和设计，程序语言用于代码、review 和测试，二者共同成为 agent 协作接口。

## 方法/架构/算法精华

Chat chain 将生命周期分为 design、coding、testing 三大阶段；coding 又包括 coding 和 code complete；testing 包括 code review 和 system testing。每个子任务中 instructor 负责推进，assistant 负责回答和实现。

记忆分为短期和长期。短期记忆保存当前阶段的多轮 utterances，保证阶段内连续性。长期记忆只保存前序阶段抽取出的 solution，而不是全量对话历史，避免上下文爆炸和无关信息干扰。

Agentization 使用 inception prompting，在每个子任务开始时注入角色、目标、工具、通信协议、终止条件和约束。对话开始后，instructor 和 assistant 自动循环，直到达到上限、两轮代码无变化或形成结论。

Communicative dehallucination 是关键机制。普通模式是 instructor 发 instruction、assistant 直接回答；dehallucination 模式允许 assistant 反过来向 instructor 请求更具体信息，再基于澄清进行正式回答。它把“我猜一个实现”改成“先确认依赖、类名、修改点、错误信息”，尤其用于 code complete、review 和 testing。

## 实验与发现

作者构建 SRDD 数据集，包含 1,200 个软件任务 prompt，覆盖 Education、Work、Life、Game、Creation 五大类和 40 个子类。评价指标包括 completeness、executability、consistency 和综合 quality。

ChatDev 在整体指标上优于 GPT-Engineer 和 MetaGPT：Completeness 0.5600，Executability 0.8800，Consistency 0.8021，Quality 0.3953；MetaGPT 的 Quality 为 0.1523，GPT-Engineer 为 0.1419。成对评估中，GPT-4 和人类评估者都更偏好 ChatDev 输出：对 GPT-Engineer，ChatDev 在 GPT-4 评估中胜率 77.08%，人评胜率 90.16%；对 MetaGPT，人评胜率 88.00%。

消融显示，流程阶段逐步提升质量：coding phase 提升 completeness，testing 对 executability 关键。去掉 communicative dehallucination 后，Quality 从 0.3953 降到 0.3094；去掉角色提示后，Executability 从 0.8800 降到 0.5800，Quality 降到 0.2212。

通信分析显示，自然语言占 57.20%，主要用于设计和需求讨论；程序语言通信主要集中在 coding、code complete、code review 和 testing。Review 中最常见问题是方法未实现、模块未导入、缺代码片段；testing 中 ModuleNotFoundError 最常见。多轮测试通信使错误逐步向成功编译状态收敛。

## 局限/适用边界

论文明确指出，ChatDev 生成的软件仍多是 prototype。Agent 往往实现简单逻辑，信息密度低，对模糊需求理解不足。例如数据库类系统可能用静态 key-value 占位而非真实外部数据库，游戏或 GUI 需求也可能只做浅层实现。

通用软件评估很难自动化。Completeness、executability、consistency 和 quality 只是初步指标，未来还需要功能完整性、鲁棒性、安全性、用户体验等维度。多 Agent 方案相对单 Agent 消耗更多 token 和时间，也有更高计算成本。

## 对 Agent Harness Engineering 的启发

ChatDev 展示了 phase-oriented harness 的价值。Agent harness 可以把复杂任务拆成有显式输入输出的阶段，每阶段只保留必要短期对话，把压缩后的 solution 传给下一阶段，从而控制上下文膨胀。

Communicative dehallucination 是一个重要编排模式：当 assistant 缺少细节时，不应盲目生成，而应进入澄清子循环。生产级 harness 可把这一点制度化为 precondition check、missing-info request、error-specific repair 和 retry gate。

不过 ChatDev 也说明，双 agent 多轮对话不能替代强验证。代码编译成功不等于满足需求，review 建议也可能停留在表层。Agent Harness Engineering 应把 ChatDev 的 chat chain 与更强 artifact contract、真实测试、依赖管理、运行日志和用户验收标准结合。
