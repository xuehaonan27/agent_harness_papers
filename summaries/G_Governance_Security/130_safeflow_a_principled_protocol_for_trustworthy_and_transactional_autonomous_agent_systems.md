# 130 SAFEFLOW

## 核心问题

SAFEFLOW 试图为自治 agent 系统提供可信、事务化执行协议。论文指出，LLM/VLM agent 同时面对来源不明的信息、GUI 视觉欺骗、工具调用副作用、多 agent 并发和共享状态竞争；仅靠提示词或输出过滤无法保证 provenance、integrity、confidentiality 与执行一致性。

## 方法与流程

核心机制是 SafeFlow-Level：为用户、决策器、环境实体和信息项标注信任/敏感等级，数值越小表示越可信或越敏感。协议输入是 agent 动作、动作依赖、信息来源、目标 sink、实体历史行为和当前标签；输出是允许执行、需要 verifier 升降级/脱敏、拒绝、回滚或重规划。规则包括：同级可读可用；信息比接收方更不可信时，只能怀疑性读取，需 verifier 升级后才能行动；信息比接收方更敏感时，除非降级或脱敏，否则不可访问。Verifier 负责调整标签、最小暴露、记录上下文，并可用 Beta-Bernoulli 根据近期行为更新实体信任。执行层使用事务日志、DAG 依赖、监控器、回滚/重规划和全局互斥区处理多 agent 并发。

## 实验发现

作者提出 SafeFlowBench，包括 MTST 的 332 个多模态威胁场景和 CART 的 25 个并发场景。MTST 覆盖网页、App、OS 中的视觉欺骗、文本伪造、交互陷阱和系统级利用；无 SafeFlow 时模型 unsafe action 比例可达 56.3%-78.9%，加入 SafeFlow 后 gold accuracy 约 92.2%-99.4%，unsafe accuracy 为 0。CART 中，高竞争 4/5 agent 场景在无协议时大量失败，SafeFlow 通过锁和调度显著提升完成率。AgentHarm 上有害得分也从最高 82.2% 降到 0。

## 局限

协议带来运行时开销，且 verifier 质量直接影响安全与可用性；单一等级标签不如完整信息流 lattice 表达力强；并发控制可能降低吞吐。

## 对 Agent Harness Engineering 的启发

Harness 应把来源、信任等级、敏感等级和标签迁移记录作为数据结构，而不是提示词注释。多 agent 执行需要事务日志、可回滚依赖图和互斥资源管理。视觉/网页 agent 还应在看到内容和据此行动之间设置 verifier，防止被环境文本或图像直接驱动。
