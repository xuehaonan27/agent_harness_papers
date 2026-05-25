# Formal-LLM: Integrating Formal Language and Natural Language for Controllable LLM-based Agents

**原 PDF 链接**：[131_formal_llm_integrating_formal_language_and_natural_language_for_controllable_llm_based_agents.pdf](../../papers/Z_Background_Surveys/131_formal_llm_integrating_formal_language_and_natural_language_for_controllable_llm_based_agents.pdf)

## 核心一句话

Formal-LLM 用 CFG/PDA 等形式语言约束 LLM agent 的规划过程，使生成计划天然满足可执行性和领域约束。

## 解决的问题

LLM agent 常生成看似合理但不可执行的计划，例如错误工具类型、重复无意义步骤、违反时间或资源约束。自然语言 prompt 难以精确表达所有硬约束，且闭源模型无法在 decoding 层直接施加强制约束。

## 核心思想

开发者把计划约束写成上下文无关文法，并转换为下推自动机。LLM 每一步只在自动机当前状态允许的动作集合中选择；若走到死路，系统回溯到前一步选择其他分支。这样把自然语言的表达力与形式语言的精确性结合起来。

## 方法/系统/算法精华

Formal-LLM 的输入是自然语言任务、领域工具集合、由开发者写出的约束 CFG/PDA、当前 PDA 状态和栈；输出是被 PDA 接受的可执行计划。CFG 描述合法计划语言，PDA 用状态、栈和转移函数监督生成。每一步系统把任务描述、历史计划、当前状态/栈和 feasible choices 填入 prompt，让 LLM 只能在自动机当前允许的动作集合中选择；若 LLM 选到死路或无可行转移，backtracking 回到前一步尝试其他分支。PDA 能表达树结构计划，适合多输入单输出工具链，例如图像/文本工具组合后再合并输出。论文还把 Formal-LLM 与 RLTF 结合：形式约束过滤无效计划，让强化学习从更多可执行轨迹获得有效 reward。

## 实验与发现

在 OpenAGI benchmark 和 TravelPlanner/日程规划等真实场景上，Formal-LLM 对 GPT-3.5、Claude-2、GPT-4 以及 Flan-T5、Vicuna、LLaMA-2 等模型均能将 valid plan 比例提升到 100%。OpenAGI 中工具按输入/输出模态分为 6 类，非法计划常见原因是把图像输出接给文本工具或生成不匹配的数据流；Formal-LLM 用 CFG 约束数据类型流转。闭源模型中，GPT-4 few-shot 最高 valid plan 为 76%，而 F-LLM 为 100%；开源模型中，LLaMA-2-13B+RLTF 仅 47%，F-LLM 与 F-LLM+RLTF 均为 100%。Task X 等树结构任务中，普通 baseline 因无法表达树形依赖得分为 0，F-LLM 能产生非零有效结果。

## 局限/适用边界

形式约束需要人工建模，复杂领域的 CFG/PDA 设计成本高，且需要维护工具签名、状态和资源约束。若约束写错或过弱，系统会稳定地产生“被自动机接受但业务错误”的计划；若约束过强，则可能排除合理解并增加回溯成本。自动机还可能限制 LLM 的创造性，适合高可执行性任务，不适合开放式头脑风暴。

## 对 Agent Harness Engineering 的启发

这篇论文说明 harness 不应只依赖自然语言安全说明。对于权限、工具前后置条件、事务顺序和资源约束，应把规则编译成可执行状态机，让 agent 只能在合法动作空间中运行。形式约束加回溯是构建可靠 agent runtime 的关键机制。
