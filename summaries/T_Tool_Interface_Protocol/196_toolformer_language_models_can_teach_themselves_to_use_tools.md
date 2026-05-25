# Toolformer: Language Models Can Teach Themselves to Use Tools

## 原 PDF 链接
https://arxiv.org/pdf/2302.04761

## 核心一句话
Toolformer 让语言模型自己在预训练文本中插入、执行并筛选 API 调用，只保留能降低未来 token loss 的调用，再微调模型学习何时、如何、用哪个工具；推理时模型生成 API 调用标记后由外部系统真实执行，再把结果续写回上下文。

## 解决的问题/问题模型
语言模型在事实查找、算术、日期、翻译等任务上不如专用工具，但人工标注工具调用昂贵且容易绑定到特定任务。论文的问题模型是：给定普通语言建模语料和少量 API 使用示例，自动构造带 API 调用的数据，使模型在零样本下自主决定是否调用工具。

## 核心思想
工具调用是否有用可以用模型自身的未来 token 预测损失衡量。若在某个文本位置插入 API 调用及结果后，后续 token 的加权交叉熵显著低于“不调用”或“只看到调用但无结果”，则该调用对模型有信息增益，可以作为训练样本。

## 方法/系统/算法精华
- 对每个 API 编写少量 demonstration prompt，让基础 LM 在 CCNet 文本中采样可能的 API 调用位置和调用参数。候选调用形如 `<API> Calculator(400 / 1400) -> 0.29 </API>`，其中调用名和输入由模型生成，结果由工具执行得到。
- 执行 API，得到文本形式结果；API 包括 question answering、Wikipedia search、calculator、calendar、machine translation。
- 对每个候选调用计算 `L_i+ = Li(e(c,r))` 与 `L_i- = min(Li(empty), Li(e(c,empty)))`，只保留 `L_i- - L_i+ >= τ_f` 的调用。
- 把保留调用线性化插入文本，如 `[Calculator(400 / 1400) -> 0.29]`，得到增强语料 C*，用普通 LM objective 微调 GPT-J 6.7B。
- 推理时模型一旦生成 API response 分隔符，就暂停解码、真实调用 API、插入结果后继续生成。论文为避免循环和复杂链式错误，在实验中每个输入最多允许一次 API 调用。

## 实验与发现
- LAMA 上 Toolformer 依靠 QA 工具明显超过同尺寸 GPT-J 和大得多的 GPT-3：SQuAD subset 33.8 vs GPT-J 17.8、GPT-3 26.8；T-REx 53.5 vs GPT-3 39.8。
- 数学任务中计算器贡献最大：ASDiv/SVAMP/MAWPS 为 40.4/29.4/44.0，显著高于 GPT-3 的 14.0/10.0/19.8；97.9% 样例会调用 calculator。
- 开放 QA 中 WebQS/NQ/TriviaQA 为 26.3/17.7/48.8，优于 GPT-J 系 baselines，但仍低于 GPT-3 在 WebQS/NQ/TriviaQA 的 29.0/22.6/65.9，主要受简单 BM25 搜索、不可浏览/改写查询和单次调用限制。
- 时间任务中 DATESET 达 27.3，远高于 GPT-3 的 0.8，主要来自 calendar 工具；TEMP LAMA 的提升更多来自 search/QA，而非 calendar。
- MLQA 各语言使用 MT 工具都有提升，但因 CCNet 微调对多语性能有时有负面影响，整体不总是优于 GPT-J。
- 语言建模 perplexity 没有因工具微调恶化；工具使用能力在约 775M 参数以上开始明显涌现，小模型难以稳定利用工具。

## 局限/适用边界
当前方法不能链式调用工具，也不能交互式浏览或重写搜索查询；API 调用是为每个工具独立采样的，因此很难学到“先查日期再问 QA”这类组合。推理时最多一次 API 调用避免循环。采样效率低，例如处理百万文档只得到少量有用 calculator 调用。是否调用工具对输入措辞敏感，且没有把工具调用成本、延迟或失败率纳入决策。

## 对 Agent Harness Engineering 的启发
Harness 可以用“调用后是否改善可验证目标”作为工具轨迹筛选信号，而不是只依赖人工标注。工具调用日志应保留调用输入、输出和对任务状态的增益，便于训练小模型的 routing/usage policy。若用于真实 agent，还需扩展到多步、可交互、成本感知和失败恢复。
