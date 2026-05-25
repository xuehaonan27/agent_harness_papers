# MetaTool Benchmark for Large Language Models: Deciding Whether to Use Tools and Which to Use

- 原 PDF 链接：[https://arxiv.org/pdf/2310.03128](https://arxiv.org/pdf/2310.03128)

## 核心一句话

MetaTool 把工具使用前的两个决策单独拿出来评测：模型是否应该用工具，以及在候选工具中该用哪个或哪些工具。

## 解决的问题/问题模型

很多工具学习基准默认给定正确工具，只评估参数填充和执行后回答。但真实 agent 首先要判断任务是否需要工具；如果需要，还要在相似工具、缺失正确工具、多工具组合等场景下做选择。论文的问题模型是：在不执行工具的前提下，评估 LLM 的工具意识、工具选择、拒选和多选能力。

## 核心思想

基于真实 OpenAI plugin 工具描述构造 ToolE 查询集，并将评测拆成 awareness 和 selection。前者判断是否该用工具，后者判断在候选工具中选择正确工具、在无正确工具时返回 none、或在多工具任务中选全工具。

## 方法/系统/算法精华

论文收集 390 个 OpenAI plugin 工具名称和描述，通过直接多样化、情绪化、关键词化和详细化 prompting 生成 21,127 个查询。为避免标签歧义，作者合并相似功能工具，并拆分多功能工具，使每个查询对应较清晰的工具标签。多工具查询只考虑两个工具的组合，先选被合并次数最多的 top-15 工具，两两组合后每组生成 5 个请求，并人工确认组合是否合理。

Awareness 任务混合 ToolE 正例与 instruction、common-sense、LIMA 等负例，输入是一个用户 query，输出是是否需要工具及理由。Selection 任务输入是 query 和候选工具列表，输出是工具名或 `none`；包括四类：在 embedding 相似工具中选择；在不同人群或场景组中选择；当正确工具及其 top-k 相似工具都不在候选中时选择 none；多工具任务中选择多个工具。指标为 Correct Selection Rate，即模型输出的工具集合与标注集合完全匹配才算正确。

## 实验与发现

Awareness 上，zero-shot 只有 ChatGPT 同时达到较高 accuracy 和 F1，很多开源模型工具意识很弱。Five-shot 对部分模型有明显提升，例如 Llama2-13B 的 F1 大幅提高，但整体仍不足。

相似工具选择中，ChatGPT five-shot CSR 约 72.94，模型间差距超过 20 个点，few-shot 增益有限。无正确工具的 reliability 任务最难，ChatGPT five-shot 约 78.49，而多数其他模型低于 20，说明模型容易为了迎合要求而 hallucinate 一个工具。工具列表越长，CSR 越低。

多工具任务中，ChatGPT 可达到较高全选正确率，但一些模型会漏选必要工具；当 prompt 明确要求选择两个工具时，Vicuna-33B 等模型显著改善，说明“输出基数”本身会影响评测。错误分析显示，错误选择经常发生在 top-5 相似工具内，且超过 15% 的错误会直接选到最相似但错误的工具。较长、更具体的工具描述通常提高选择率，但不同下游模型对描述改写的偏好不同。

## 局限/适用边界

数据来自 OpenAI plugin 生态，并大量使用 LLM 生成查询，未必覆盖真实企业工具调用流量。Benchmark 不执行 API，因此不能评估参数、权限、副作用和执行后恢复。候选工具列表是受控构造，不等同于开放式工具发现。

## 对 Agent Harness Engineering 的启发

工具路由评测必须包含“不要用工具”和“没有合适工具”的负例，否则 agent 会学会过度调用。工具描述是模型可见的 API surface，需要像产品接口一样迭代和按模型验证。多工具选择应分别评估漏选、过选、顺序依赖和并行可用性。
