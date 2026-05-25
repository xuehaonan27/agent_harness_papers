# ToolLLM: Facilitating Large Language Models to Master 16000+ Real-World APIs

## 原 PDF 链接
https://arxiv.org/pdf/2307.16789

## 核心一句话
ToolLLM 用 ToolBench 数据工程、DFSDT 搜索式轨迹标注、ToolEval 自动评测和 API retriever，把开源 LLaMA 系模型训练成能在 16K+ 真实 REST API 上执行多步工具调用的 ToolLLaMA。

## 解决的问题/问题模型
开源 LLM 的 instruction tuning 多集中在语言任务，缺少真实 API 使用能力。真实场景中模型需要从大量 API 中检索相关工具、阅读文档、规划多步调用、处理 API 返回与失败，再产出最终答案。论文把该问题构造成“用户指令 -> 相关 API 集 -> 多轮 API 调用轨迹 -> 最终答案”的训练和评测闭环。

## 核心思想
用 ChatGPT 自动构造大规模真实 API 任务，但不用单一路径 ReACT 标注，而用 depth-first search-based decision tree 扩展多个候选行动路径，允许放弃失败节点并回溯，直到找到可执行 solution path。再用这些轨迹监督 ToolLLaMA，并用 retriever 让模型不依赖人工给定工具集。

## 方法/系统/算法精华
- API collection：从 RapidAPI 先抓取 10,853 个工具、53,190 个 API，经过可用性、响应质量和延迟过滤，保留 3,451 个高质量工具、16,464 个 API。
- Instruction generation：按 single-tool、intra-category multi-tool、intra-collection multi-tool 三类采样 API，用 ChatGPT 生成近 200K 个合格 instruction/API 对。
- Solution path annotation：把每个 API 作为 ChatGPT function，动作格式包含 thought、API name、parameters，并加入 “Finish with Final Answer” 和 “Finish by Giving Up”。
- DFSDT 相比 ReACT 能在错误调用或 API 无效时扩展新节点；最终得到 126,486 个 instruction-solution path 对和 469,585 次真实 API 调用。
- ToolEval 用 ChatGPT 评估 pass rate 和 win rate；与人工标注的一致率分别为 87.1% 和 80.3%。
- API retriever 是基于 BERT-base/Sentence-BERT 的 dense retriever，用 instruction 与 API 文档对比学习训练。

## 实验与发现
- API retriever 在三类任务的平均 NDCG@1/@5 为 78.0/84.9，显著高于 Ada 的 49.6/45.4 和 BM25 的 18.5/17.0。
- ChatGPT 上 DFSDT 平均 pass rate 64.8，远高于 ReACT 的 40.2；GPT-4 + DFSDT 为 71.1，说明搜索式决策本身能提升强模型。
- ToolLLaMA + DFSDT 平均 pass/win 为 66.7/60.0，接近 ChatGPT + DFSDT 的 64.8/64.3，并明显超过 Claude-2 + DFSDT 的 22.6/43.5 和 Text-Davinci-003 + DFSDT 的 43.1/46.3。
- ToolLLaMA + DFSDT-Retriever 平均 pass/win 为 67.3/63.1，使用检索的 top-5 API 甚至略优于 oracle API 集，作者认为检索器有时能找到功能更好的替代 API。
- OOD 到 APIBench 时，ToolLLaMA + 自家 retriever 在 HuggingFace/TorchHub/TensorHub 的 AST accuracy 为 16.77/51.16/40.59；oracle 下达到 88.80/85.88/88.62，显示跨域泛化可行但检索仍是瓶颈。
- Vicuna 和 Alpaca 在 ToolBench 上 pass/win 为 0，表明普通对话 instruction tuning 几乎没有覆盖真实工具使用行为。

## 局限/适用边界
数据生成、轨迹搜索和评测大量依赖 ChatGPT，可能继承其偏好与错误。RapidAPI 的服务可用性、付费限制和响应时变性会影响复现。ToolEval 是 LLM-as-judge，虽与人工相关但不是绝对真值。工具安全、权限和副作用治理不是论文重点。

## 对 Agent Harness Engineering 的启发
大型工具生态需要完整数据飞轮：采集文档、过滤可用工具、生成任务、真实执行、记录轨迹、训练调用模型和检索器。规划器应支持回溯和放弃失败路径，而不是线性 ReACT。评测应同时看 pass、相对 win、真实 API 调用日志和检索质量，且允许“检索到可替代工具”这一真实场景。
