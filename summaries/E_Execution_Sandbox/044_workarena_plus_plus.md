# WorkArena++: Towards Compositional Planning and Reasoning-based Common Knowledge Work Tasks

**原 PDF 链接**：[papers/E_Execution_Sandbox/044_workarena_towards_compositional_planning_and_reasoning_based_common_knowledge_work_tasks.pdf](../../papers/E_Execution_Sandbox/044_workarena_towards_compositional_planning_and_reasoning_based_common_knowledge_work_tasks.pdf)

## 核心一句话

WorkArena++ 把企业网页任务从原子 UI 操作推进到组合式知识工作流程，用 682 个 ServiceNow 任务检验 web agent 的规划、检索、推理、记忆和不可行任务识别能力。

## 解决的问题

已有 web agent benchmark 多数是玩具 UI、单步网站操作或明确指令任务，难以衡量 agent 能否完成真实办公室中的多页、多源、多约束工作。WorkArena 原版虽然使用真实企业平台，但以 L1 原子任务为主，如填表、排序、菜单导航，复杂规划和知识整合压力不足。

## 核心思想

把简单任务作为可组合 building blocks，构造真实工作流；同一工作流提供 L2 与 L3 两种难度。L2 直接给出明确步骤，L3 则模拟员工接票：agent 需要读 ticket、查知识库、记住任务细节并自行组织执行流程。

## 方法/系统/算法精华

Benchmark 包含 341 个工作流，按 L2/L3 展开为 682 个任务，覆盖五类能力：规划与问题求解、信息检索、数据驱动决策与逻辑/算术推理、复杂记忆、上下文理解和不可行任务判断。输入是 BrowserGym chat 中的自然语言目标：L2 直接给步骤和字段，L3 只给“请完成任务”并把关键内容放在 ServiceNow ticket 和知识库文章里；输出是网页/数据库状态变化、chat 回答，或 `report_infeasible`。系统基于 ServiceNow Personal Developer Instance，增加 10 个虚构公司品牌与 UI 主题以提升视觉多样性；每个任务在新用户账号中运行，结束后删除，降低并行评测污染。任务通过组合 setup、teardown、oracle 和 validator 实现；oracle 是 Playwright 人工编码解法，可顺序组合成复杂工作流，并能生成 ground-truth observation/action trace，用于微调数据。

## 实验与发现

作者评测 GPT-3.5、GPT-4o、GPT-4o-vision、Llama3-70B、Mixtral-8x22B，并使用 BrowserGym 的 AXTree、动作历史、错误反馈和高层 bid action；agent 动作空间限制为 chat、infeas 和 bid primitives，避免直接执行任意浏览器代码。评测 curriculum 从任务桶中采样 235 个 L2、235 个 L3 实例，并用 validator 检查 ServiceNow 数据库和前端状态。结果非常困难：L3 上所有模型成功率均为 0；L2 上只有 GPT-4o 与 GPT-4o-v 有少量成功，整体约 3.0% 与 3.8%，主要集中在复杂记忆任务。人类在 98 个子集任务上成功率 93.9%，而同一子集 GPT-4o 仅 2.1%，说明任务可解但现有 agent 差距巨大。

## 局限/适用边界

任务仍局限在 ServiceNow 平台，未覆盖跨软件协作、外部文档、邮件、表格等更广泛办公环境。安全、鲁棒性和恶意交互不是本文主要评测对象。虽然有视觉主题变化，但交互范式仍是单一企业平台，不能完全代表所有知识工作场景。

## 对 Agent Harness Engineering 的启发

真实 agent harness 不能只测“能否点对按钮”，应把评测单元提升为可组合工作流：接收任务、查资料、抽取数据、做决策、写回系统、关闭工单。L3 ticket 机制很有价值，可用于构造更接近生产的任务入口。工程上还应内置任务级账号/数据库隔离、可复现 seed、oracle trace、validator 与失败轨迹分析，使 benchmark 同时服务评测、训练和回归调试。
