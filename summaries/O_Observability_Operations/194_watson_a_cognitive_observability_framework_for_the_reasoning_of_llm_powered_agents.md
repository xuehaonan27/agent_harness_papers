# Watson: A Cognitive Observability Framework for the Reasoning of LLM-Powered Agents

**原 PDF 链接**：[194_watson_a_cognitive_observability_framework_for_the_reasoning_of_llm_powered_agents.pdf](../../papers/O_Observability_Operations/194_watson_a_cognitive_observability_framework_for_the_reasoning_of_llm_powered_agents.pdf)

## 核心一句话

Watson 提出“认知可观测性”：在不改变原 agent 行为的前提下，事后恢复其可能的推理路径，用于调试和修正。

## 解决的问题

传统 observability 能告诉开发者延迟、token、工具调用和错误位置，却很难解释 agent 为什么选择某个动作。直接要求模型输出 chain-of-thought 会改变输入分布和行为，且后验解释可能不忠实。

## 核心思想

Watson 使用一个与原 agent 配置一致的 surrogate agent。原 agent 只产生正常输出；surrogate 在事后读取原始 prompt 和输出，生成能连接二者的推理路径，再用 attribution 方法验证这些路径是否与原 prompt 中真正影响输出的部分一致。

## 方法/系统/算法精华

框架输入是 primary agent 的原始 prompt、最终输出、模型/解码配置和可选工具上下文；输出是一组通过验证的候选 reasoning traces、prompt attribution 分数和聚合后的 meta-reasoning。流程包含三步。第一，镜像 primary agent 的模型与解码参数，构造不参与原任务执行的 surrogate agent。第二，用 FIM 或 RepCoT 生成推理路径：FIM 把原 prompt 作为 prefix、原输出作为 suffix，在中间补全推理；若模型不支持 FIM，则重复生成 CoT，并丢弃不能产生与 primary 输出语义等价答案的路径。第三，用 PromptExp 将 prompt 分成句子、换行和代码块，遮蔽组件并比较输出概率变化，得到高/低贡献片段；再让 judge 判断候选 reasoning 是否主要依赖高贡献片段而非低贡献片段。多条通过验证的路径再聚合成 meta-reasoning，用于人工调试或自动修正。

## 实验与发现

论文在 MMLU、AutoCodeRover 和 OpenHands/SWE-bench-lite 上评估。MMLU 中 Watson 对 Pass@3 有趋势性提升但统计显著性不足；AutoCodeRover 有效样本 103 个，response-only self-reflection 为 71 个正确，Watson-aided 为 75 个；OpenHands 有效样本 57 个，从 33 个到 34 个。手工案例显示 Watson trace 能指出 agent 错误关注测试文件或忽略关键实现位置。

## 局限/适用边界

Watson 恢复的是“可信的可能推理”，不是对模型内部真实机制的完整证明；surrogate 与 primary 即使配置一致，也不保证内部决策路径相同。FIM 依赖模型能力，RepCoT 需要多次采样和语义等价过滤，成本较高。Prompt attribution 的分段粒度、遮蔽方式和 judge 可靠性会影响验证质量，实验提升多为趋势而非决定性。

## 对 Agent Harness Engineering 的启发

Agent harness 需要区分 operational observability 与 cognitive observability。前者记录发生了什么，后者帮助解释为什么。Watson 的价值在于把失败定位从“哪个工具错了”推进到“agent 基于哪些上下文走向错误决策”，适合作为按需调试、审计和自动生成修复 hint 的模块。
