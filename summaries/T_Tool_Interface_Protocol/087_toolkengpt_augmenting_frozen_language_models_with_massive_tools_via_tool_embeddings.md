# ToolkenGPT: Augmenting Frozen Language Models with Massive Tools via Tool Embeddings

- 原 PDF 链接：[https://proceedings.neurips.cc/paper_files/paper/2023/file/8fd1a81c882cd45f64958da6284f4a3f-Paper-Conference.pdf](https://proceedings.neurips.cc/paper_files/paper/2023/file/8fd1a81c882cd45f64958da6284f4a3f-Paper-Conference.pdf)

## 核心一句话

ToolkenGPT 把每个工具表示成可学习的“工具 token”，在冻结语言模型上只训练工具嵌入，使模型能像预测词一样选择大量工具，再用工具专属提示完成参数填充。

## 解决的问题/问题模型

工具增强 LLM 有两种常见路线：全量/参数高效微调能学会工具，但成本高且工具集合固定；in-context tool learning 可插拔，但上下文装不下大量工具示例，工具数量上升后性能快速下降。论文关注的问题是：如何在冻结模型下扩展到大量工具，同时保持低训练成本和一定可插拔性。

## 核心思想

在语言模型输出头旁边增加工具嵌入矩阵 `W_tau`，与原词表矩阵 `W_v` 拼接后一起参与 next-token softmax。推理时模型既可以生成普通词，也可以生成某个工具 token；一旦选中工具 token，系统暂停普通生成，切到该工具的参数生成 prompt，执行工具，再把结果插回上下文。这里的输入是当前推理上下文，输出要么是普通 token，要么是一个可执行 toolken；tool mode 的输出则是该工具的参数字符串。

## 方法/系统/算法精华

ToolkenGPT 有 reasoning mode 和 tool mode。reasoning mode 负责决定是否调用工具以及调用哪个工具；tool mode 使用同一个冻结 LM，但换成该工具的少量 in-context 演示，让它补全参数。工具执行结果作为文本观察返回后，模型继续推理。这个设计把“工具选择”训练成 embedding 参数，把“参数填充”保留为 prompt/ICL 问题，因此新增工具时理论上只需扩展并训练少量 toolken embedding，而不用更新 LM 主干。

训练时只优化工具嵌入，不更新语言模型参数。带工具轨迹的数据会把工具返回片段的第一个 token 替换成对应 toolken，后续结果 token 用 `[N/A]` mask 掉，使损失只推动模型在正确位置预测 toolken，而不是背诵工具输出。训练数据既可来自人工/监督工具轨迹，也可由 ChatGPT 根据工具文档合成；FuncQA 中每个算子只用少量模板生成一跳训练样本，但模型仍要在多跳测试中反复选工具。

## 实验与发现

数值推理中，GSM8K-XL 上 ToolkenGPT 约 0.33，接近或略高于 ReAct，明显高于普通 CoT；FuncQA 单跳和多跳任务上也优于 ReAct，尤其当工具数量增加到 13 个时优势更明显。

知识问答 KAMEL 中，每个 Wikidata relation 被封装为一个查询工具，最多 234 个关系工具时，监督训练的 ToolkenGPT 表现最好；无领域数据时，合成数据训练的 ToolkenGPT 也优于 in-context 方法。ICL 在工具数量超过约 30 后因上下文限制明显崩溃，而 toolken 方式只增加输出头中的候选工具嵌入，不把所有工具示例塞进 prompt。

VirtualHome 具身规划中，ToolkenGPT 学到环境相关 affordance，grounding 准确率达到 1.00，可执行率约 0.82，成功率约 0.68，显著高于 grounded decoding baseline。成本上，FuncQA/LLaMA-7B 设置中，ToolkenGPT 可在单张 RTX3090 上约 2 分钟训练，而 LoRA 约需 8 张 A100 训练 40 分钟。

## 局限/适用边界

方法需要访问模型输出头和 logits，因此不适合只能调用闭源 API 的场景。每个工具仍需要演示或合成轨迹，工具更新也需要更新嵌入。参数生成仍依赖 prompt，不能保证复杂 API 参数完全正确。实验多为受控任务，不覆盖复杂权限、网络错误和真实工具生态漂移。

## 对 Agent Harness Engineering 的启发

对于稳定、高频、大规模工具集合，可以把“工具选择器”训练成轻量模型组件，而不是每次在 prompt 中检索和注入大量工具描述。Harness 可把工具选择与参数填充分层：前者用 learned selector，后者用工具专属 schema/prompt。合成工具轨迹可用于冷启动路由，但需要与真实执行日志闭环校准。
