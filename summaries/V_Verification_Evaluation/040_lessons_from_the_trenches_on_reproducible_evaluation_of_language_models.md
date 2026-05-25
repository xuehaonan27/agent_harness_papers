# Lessons from the Trenches on Reproducible Evaluation of Language Models

## 原 PDF 链接

https://arxiv.org/pdf/2405.14782

## 核心一句话

语言模型评测的可复现性不只取决于数据集和模型，还取决于 prompt、后处理、任务版本、模型输出、统计不确定性和可执行评测代码是否完整暴露。

## 解决的问题/评测对象

论文总结 EleutherAI 三年维护 Language Model Evaluation Harness（lm-eval）的经验，讨论语言模型评测中自然语言答案难判定、benchmark 设计偏差、实现细节不透明、API/模型漂移、跨论文抄结果等问题。评测对象是通用 LM/LLM 在多类 NLP benchmark 上的评测协议本身。

## 核心思想

作者把 LM 评测中的核心难题概括为“语义等价但表面形式不同”的 Key Problem：如果不用人工标注，就必须在多选、字符串匹配、自动指标、LLM-as-judge 等折中方案间选择，而每种方案都会引入偏差。解决路径不是宣称某个指标完美，而是把评测过程工程化、版本化、日志化，并明确报告不确定性。

## 方法/指标/基准设计精华

- 最重要的实践建议：公开精确 prompt 和评测代码；尽量不要跨实现复制结果；公开模型逐样本输出；先做小批量定性检查；报告统计不确定性和多随机种子/多 prompt 结果。
- lm-eval 将任务封装为 Task：输入是数据集样本、prompt/rendering 规则、请求类型、后处理函数和指标函数；输出是逐样本模型请求、原始模型输出、后处理结果和聚合指标。
- Task 可用 YAML 配置或 Python subclass 实现，任务配置会记录数据源、prompt 格式、few-shot 设置、停止条件、答案抽取逻辑和 metric 计算，避免“同名 benchmark 不同协议”混用。
- 支持三类基础请求：conditional loglikelihood/multiple choice、rolling loglikelihood/perplexity、generate-until。Multiple-choice 既可用原始 loglikelihood，也可做 token-length/byte-length normalization，例如 `acc_norm`。
- 任务实现带版本字段，任务改动影响得分时递增版本，避免同名 benchmark 下不同协议混用。
- 支持 per-sample logging 和标准误报告；标准误用 bootstrap 或样本标准差除以样本数平方根估计。

## 实验与发现

论文以 BigScience multiprompt、ARC/MMLU prompt 风格对比等案例展示：即使评分标准相同，prompt 模板、选项表示、cloze vs. MMLU-style、答案字母 vs. 答案文本等实现差异也会显著改变模型分数，甚至影响模型间相对排序。ARC Challenge 与 MMLU 的对比只需修改少量 lm-eval 配置行就能制造不同协议，说明很多论文复制 leaderboard 数字时实际比较的是 prompt/后处理差异。许多老 benchmark 的原始论文并非按今天的 prompted evaluation 使用，导致“同一 benchmark”常常已经变成多个不兼容协议。

## 局限/适用边界

lm-eval 降低复现门槛，但不能决定“正确”的 benchmark，也不能消除数据污染、API 退役、模型版本漂移、训练随机性或 prompt 分布偏移。论文报告的标准误主要覆盖数据抽样不确定性，不覆盖模型重训、时间漂移、prompt 选择等更高层方差。

## 对 Agent Harness Engineering 的启发

Agent harness 应把评测协议当作一等产物：prompt、工具接口、停止条件、后处理、任务版本、逐轨迹日志和模型配置都必须可追溯。分数旁边应默认带不确定性、样本级输出和任务实现 commit；否则 leaderboards 容易比较的是 harness 差异，而不是 agent 能力差异。
