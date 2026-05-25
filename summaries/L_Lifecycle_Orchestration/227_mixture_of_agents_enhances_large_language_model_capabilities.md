# Mixture-of-Agents Enhances Large Language Model Capabilities

## 原 PDF 链接

https://arxiv.org/pdf/2406.04692

## 核心一句话

Mixture-of-Agents (MoA) 把多个现成 LLM 当作分层的 proposer 与 aggregator agent，通过“生成多个候选 -> 综合成更好答案 -> 再综合”的提示级编排，在不微调模型的情况下显著提升回答质量。

## 解决的问题/系统目标

论文要解决的是：当可用 LLM 越来越多、各模型能力各有侧重时，如何不重新训练大模型，也能利用多个模型的互补能力。目标不是构造一个新的单体模型，而是在推理时构造一个可插拔的多模型 harness，让不同模型贡献候选、证据、风格和局部强项，再由聚合模型综合。

从生命周期/编排角度看，这篇论文关注的是“模型级组合”：如何选择参与者、如何设置层数和宽度、如何在质量、成本、延迟之间取舍，以及如何把中间自然语言输出作为可审计的协作状态。

## 核心思想

论文提出 LLM 的 “collaborativeness” 现象：一个模型看到其他模型的回答后，往往能生成比自己独立作答更好的答案，即便辅助回答本身质量低于该模型独立输出。

MoA 将模型分成两类角色：

- Proposer：提供有用、多样的参考回答；单独表现未必最好，但能给聚合器提供信息增益。
- Aggregator：从多个候选中识别强点、修正错误、合成高质量回答。

核心设计不是投票或 rerank，而是让 aggregator 生成一个新的综合答案。实验也显示 MoA 明显优于让 LLM 只从候选答案中选一个的 ranker。

## 方法/架构/算法精华

MoA 是一个分层结构：第 1 层的多个模型独立回答用户问题；第 2 层的多个模型看到原始问题和上一层所有输出后，再生成综合回答；这一过程重复若干层，最后通常只保留一个最终 aggregator 输出。

形式上，每层有 `n` 个 agent，每个 agent 可以是不同 LLM，也可以复用同一模型通过采样产生多个输出。模型间交互完全通过文本提示完成，不需要访问权重、激活或训练过程。

关键 prompt 是 Aggregate-and-Synthesize：要求 aggregator 批判性评估多个模型输出，识别偏差或错误，并生成结构清晰、准确、完整的新回答，而不是复制某个候选。

默认配置使用 6 个开源模型作为 proposer，包括 Qwen1.5、WizardLM、Llama 3、Mixtral、DBRX 等；最终聚合器常用 Qwen1.5-110B。论文还定义了 MoA-Lite，减少层数并使用更便宜的聚合器，以换取更好的成本/质量平衡。

一个重要发现是“多样性比重复采样更有价值”：同样数量的候选中，来自不同模型的 multiple-proposer 设置通常优于同一模型多次采样的 single-proposer 设置。

## 实验与发现

在 AlpacaEval 2.0 上，纯开源 MoA 达到 65.1% LC win rate，高于 GPT-4 Omni 的 57.5%；使用 GPT-4o 作为最终聚合器的 MoA 达到 65.7%；MoA-Lite 也达到 59.3%。

在 MT-Bench 上，MoA w/ GPT-4o 得分 9.40，MoA 得分 9.25，均处于强模型区间；在 FLASK 上，MoA 相对单个 Qwen aggregator 提升了 robustness、correctness、efficiency、factuality、commonsense、insightfulness、completeness 等维度，但 conciseness 较弱，输出更容易变长。

消融结果说明：

- proposer 数量增加通常提升质量；2 层、6 proposer 的 multiple-proposer 达到 61.3%，而 `n=1` 只有 47.8%。
- 多模型候选优于同模型多采样。
- WizardLM 是强 proposer，但不是强 aggregator；Qwen、Llama 3、GPT-4o 更适合综合。
- aggregator 的最终答案与高偏好候选之间存在正相关，但并非简单复制，而是吸收多个候选的强点。

成本分析显示，MoA-Lite 可以在接近 GPT-4o 成本的情况下取得更高质量，并且在某些设置下比 GPT-4 Turbo 质量更高、成本更低。

## 局限/适用边界

MoA 的主要代价是延迟，特别是 Time to First Token：必须等前一层多个模型完成后，下一层才能开始聚合。层数越深，用户感知延迟越高。

它也依赖候选答案质量和多样性。如果所有 proposer 都系统性犯同类错误，aggregator 未必能恢复。对需要执行工具、验证代码、运行测试的任务，MoA 本身只提供文本综合，不提供环境交互或事实校验。

评估较依赖 LLM-as-judge 和偏好类 benchmark；在软件工程 agent 中应把 MoA 结果接入真实测试、静态检查、审查器和执行反馈，而不是把聚合答案直接视为正确补丁。

## 对 Agent Harness Engineering 的启发

MoA 给 harness 设计的最大启发是：模型编排本身可以成为一层可配置的运行时能力。一个软件工程 agent 不必绑定单一模型，而可以在规划、代码定位、补丁生成、审查和总结阶段使用不同 proposer/aggregator 组合。

可组合 harness 应显式建模角色：planner、localizer、patch proposer、test runner、reviewer、aggregator，而不是只暴露“一个 agent”。中间产物也应进入 event log，保留“哪个模型提出了什么、聚合器采纳了什么、最终为何选择该方案”的 provenance。

MoA 还提醒我们把成本和延迟当作一等配置项：宽度、层数、模型选择、是否启用高价 final aggregator，都应能按任务风险动态调整。对高风险代码变更可以启用多 proposer 和强 aggregator；对简单修改则使用 lite 路径。

在 ACI/SDK 层面，MoA 更适合作为“思考和候选合成 harness”，而不是直接执行环境。它应与 SWE-agent/OpenHands 这类 Action-Observation loop 结合：MoA 生成候选计划或补丁，执行 harness 负责运行测试、收集观察，再把观察反馈给下一轮聚合。
