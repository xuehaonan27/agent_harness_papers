# CRAFT: Customizing LLMs by Creating and Retrieving from Specialized Toolsets

## 原 PDF 链接
https://openreview.net/pdf?id=G0vdDSt9XM

## 核心一句话
CRAFT 离线从训练样例中生成、抽象、验证、去重出领域专用代码工具集，推理时按问题/函数名/docstring 多视角检索工具，让 LLM 不微调也能适配新领域。

## 解决的问题/问题模型
通用 API 集往往不覆盖某个任务域的细粒度操作，直接让 LLM 生成代码又容易错。论文的问题模型是：给定某领域训练样例，先自动构建可复用工具库；测试时给定新问题，从工具库中检索相关 snippets，加入 prompt 并执行生成的代码。

## 核心思想
把“创建工具”从在线推理中移到离线构建阶段，并用验证和去重保证工具质量。工具不应只是某题的解法代码，而要被抽象成带通用函数名和 docstring 的可复用 API；检索时不能只按问题相似度，还要用模型预测的函数名和 docstring 多视角匹配。

## 方法/系统/算法精华
- Tool creation 四步：Generation、Abstraction、Validation、Deduplication。
- Generation 用 SimCSE 表征做 min-max 多样性采样，每轮选择与已有样本最不相似的问题，再让 GPT-4 生成可执行 Python 解法。
- Abstraction 把特定变量和内部调用文本改成通用参数，生成函数名和 docstring。
- Validation 让 GPT-4 调用抽象工具解决原问题，失败工具丢弃。
- Deduplication 按函数名和参数个数分组，对重复组让 GPT-4 选更通用的实现。
- Tool retrieval 让 evaluated LLM 先描述自己需要的函数名和 docstring，再分别按问题、函数名、docstring 与工具库三路相似检索，按出现频次投票选工具。

## 实验与发现
- GPT-3.5-Turbo backbone 下，CRAFT 在 VQA 任务上显著优于 ViperGPT：GQA SAcc/F1 45.4/48.8 vs 35.0/36.9，OK-VQA 33.4/43.0 vs 15.4/24.7，A-OKVQA 30.8/40.6 vs 15.6/23.0。
- 在 TabMWP 上 CRAFT accuracy 88.4，优于 Vanilla 80.6 和 CREATOR 81.0，但 BM25 retrieval baseline 89.2 略高，作者认为该数据集模式较简单。
- 在 MATH algebra 上 CRAFT 68.1，高于 Vanilla 58.2、External tools 41.1、CREATOR 65.0。
- 去掉 abstraction 会明显降分，例如 GQA SAcc 45.4 -> 37.1；去掉 Name 或 Docstring 检索视角也大幅下降，证明多视角检索重要。
- GPT-4 backbone 上 CRAFT 仍优于 ViperGPT：GQA 55.6 vs 51.4，OK-VQA 39.0 vs 36.7，A-OKVQA 35.3 vs 32.8，但提升幅度小于 GPT-3.5。
- 工具库规模从 0 到 261/337/525 时，三个 VQA 数据集 soft accuracy 持续上升。
- 工具复杂度较低：VQA/Tabular/Math 平均 cyclomatic complexity 为 2.64/2.07/1.34；工具数为 525/181/282，工具类数为 195/23/234。

## 局限/适用边界
CRAFT 当前基于代码生成，因此更适合能写成代码函数的任务。效果依赖 backbone 使用工具的能力，作者在 pilot 中发现一些开源模型接近随机。工具构建成本约 2500 美元，且数学只评估 MATH algebra 子集。静态工具库也需要维护和版本更新。

## 对 Agent Harness Engineering 的启发
Agent skill registry 应该有离线构建流程：从任务样例生成候选 skill、抽象接口、跑回归验证、去重合并，再进入线上检索。检索 metadata 不应只包含自然语言描述，还应包含来源问题、函数名、docstring、测试样例和复杂度。工具库规模扩展应伴随多样性与可维护性指标，而不只是数量。
