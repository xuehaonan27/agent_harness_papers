# GAIA: A Benchmark for General AI Assistants

- 原 PDF 链接：[`papers/V_Verification_Evaluation/146_gaia_a_benchmark_for_general_ai_assistants.pdf`](../../papers/V_Verification_Evaluation/146_gaia_a_benchmark_for_general_ai_assistants.pdf)
- 核心一句话：GAIA 用 466 个概念简单但需真实世界检索、文件处理、多模态、推理和工具使用的问题，证明当前助手离可全自动完成普通人任务仍有很大差距。

## 解决的问题/评测对象

GAIA 评测 general AI assistant 的端到端任务完成能力，而不是单一知识、考试或多选题能力。当前 LLM 已在很多专业考试上接近或超过人类，但这不等于能稳健完成普通用户的真实任务。论文希望评测那些人类容易理解、答案易验证、但 AI 需要多步执行和工具组合才能完成的问题。

## 核心思想

GAIA 的设计哲学是“人类简单，AI 困难”：问题通常只需平均人类通过搜索、阅读文件、计算和推理就能解决，但答案在训练数据中不应以明文存在。输出被限制为短 factoid：数字、少量字符串或逗号分隔列表，因此可以用近似 exact match 自动评分，避免开放式生成需要再用模型 judge。

## 方法/指标/基准设计精华

GAIA 包含 466 个问题，其中 166 个作为带标注开发集，300 个保留答案用于 leaderboard。题目有时附带图片、电子表格、PDF、音频等文件。按 annotator 解题步骤数和工具数粗分 Level 1/2/3：Level 1 通常无需工具或一个工具且不超过 5 步；Level 2 约 5 到 10 步并组合工具；Level 3 需要更长动作序列和多工具访问。

能力覆盖包括 web browsing 355 题、coding 154 题、multi-modality 138 题、diverse filetype reading 129 题，另有 32 题无需特殊工具。评估协议是 zero-shot prompt，要求模型以 `FINAL ANSWER` 格式结束；评分函数对答案类型做 normalization 后与 ground truth 做 quasi exact match。

题目验证是 benchmark 的核心成本。每道题由创建者给答案和元数据，再由两名新 annotator 独立作答；三者一致才验证通过，若分歧则修订或移除。约 68% 题目可直接通过，整体人类验证成功率估计为 92%，每题创建加验证约需 2 小时。

## 实验与发现

论文报告人类总体 92%，GPT-4 equipped with plugins 约 15%。按难度看，即使工具增强 GPT-4，在最简单 Level 1 也未超过 30%，最难 Level 3 为 0%。没有工具的 GPT-4 主要靠记忆或文本推理，无法处理文件、多模态和动态 web；手动选择插件的 GPT-4 显示出 backtracking 和 query refinement 等更像 agent 的行为。AutoGPT-4 能自动选工具，但 Level 1/2 表现不如预期且速度慢，说明工具 orchestration 不是“给工具就会用”。

Web search baseline 在 Level 1 可找到部分答案，但对稍复杂组合查询失效。难度层级与模型表现相关，支持 Level 1/2/3 划分的有效性。

## 局限/适用边界

GAIA 只评最终答案，不评路径、工具调用日志、信息源质量或中间安全性；不同错误模块的归因困难。GPT-4 plugins 评测依赖人工选择插件，被作者明确视为 oracle estimate，不易复现。题目依赖真实 web，证据可能变化、消失或受 robots.txt 限制；benchmark 会随时间污染或失效。题目全部为标准英语且大量依赖英语 web，不覆盖多语言与文化多样性。exact match 也会惩罚格式细节。

## 对 Agent Harness Engineering 的启发

端到端助手 benchmark 应尽量把输出收敛到可自动验证的短答案，但这会牺牲路径评测，需要额外日志层补足。题目创建要把“唯一答案”作为硬标准，并用独立 annotator 验证歧义。真实 web benchmark 必须维护版本化证据、失效题清理和新增题机制。对 agent harness 来说，GAIA 的价值不在细分工具能力，而在提醒我们：最终正确答案、可复查证据链、工具 trace 和网页漂移治理要一起设计。
