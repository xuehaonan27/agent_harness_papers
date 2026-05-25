# SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering

## 原 PDF 链接

https://arxiv.org/pdf/2405.15793

## 核心一句话

SWE-agent 证明了 Agent-Computer Interface (ACI) 是软件工程 agent 的关键能力层：不改模型权重，仅通过更适合 LLM 的搜索、查看、编辑、反馈和 guardrail，就能显著提升自动修复真实 GitHub issue 的成功率。

## 解决的问题/系统目标

传统 Linux shell 是给人类专家和脚本设计的，不是给 LLM agent 设计的。agent 在裸 shell 中常见问题包括：不知道如何稳定编辑局部代码、`grep/cat` 输出过长、无输出命令导致不确定、错误编辑后难恢复、上下文被旧观察污染。

SWE-agent 的目标是构建一个 LM-friendly 的软件工程工作界面，让 agent 能在仓库中定位 bug、查看文件、编辑代码、运行测试，并通过执行反馈迭代修复 SWE-Bench 等真实任务。

## 核心思想

论文提出 ACI 概念：LM agent 是一种新的计算机用户，因此需要专门为其设计 interface。ACI 同时定义 agent 可用的命令动作，以及环境如何把状态和执行结果反馈给 agent。

有效 ACI 的设计原则包括：

- 动作要简单易懂，文档短，参数少。
- 动作要紧凑高效，一个动作应完成有意义的高层操作。
- 环境反馈要信息充分但简洁。
- guardrail 要阻断常见错误并帮助 agent 快速恢复。

这把软件工程 agent 的能力问题从“只调 prompt/model”扩展为“设计 agent 使用计算机的产品界面”。

## 方法/架构/算法精华

SWE-agent 仍采用 ReAct 风格循环：每一步模型生成 thought 和 command，环境执行 command 后返回 observation。

ACI 的主要组件：

- 搜索/导航：`find_file`、`search_file`、`search_dir` 用于按文件名或字符串搜索，返回摘要化结果；当结果过多时提示 agent 收窄查询。
- 文件查看器：`open` 打开文件，窗口默认最多显示约 100 行，带完整路径、总行数、省略行数和行号；`scroll_up`、`scroll_down`、`goto` 控制视窗。
- 文件编辑器：`edit start:end` 替换当前打开文件的行区间；编辑后自动展示更新后的文件片段，避免 agent 额外查询。
- lint guardrail：编辑引入语法/编译类错误时拒绝应用变更，展示“如果应用会怎样”、原始代码和错误信息，让 agent 重新编辑。
- 上下文管理：系统提示包含命令说明和示例；格式错误会返回明确错误；老 observation 被折叠，只保留最近关键上下文，降低干扰。

SWE-agent 并没有删除 shell，而是在 shell 之上提供更适合 LLM 的高层动作，让 agent 必要时仍可运行 Python、pytest 和常规命令。

## 实验与发现

主结果：SWE-agent with GPT-4 Turbo 在完整 SWE-Bench test set 上解决 12.47% (286/2294) 任务，在 SWE-Bench Lite 上解决 18.00% (54/300)。Claude 3 Opus 版本在完整集为 10.46%，Lite 为 13.00%。

与基线相比：

- RAG 基线在完整 SWE-Bench 上只有约 1.31%/3.79%。
- Shell-only agent 在 SWE-Bench Lite 上为 11.00%。
- SWE-agent 相比 Shell-only 有明显提升，说明 ACI 本身贡献很大。

HumanEvalFix 上，SWE-agent with GPT-4 Turbo 在 Python/JS/Java 上分别约 87.7%、89.7%、87.9% pass@1，显著高于非交互代码模型。

ACI 消融很关键：

- 去掉专用 edit 接口，SWE-Bench Lite 从 18.0% 降到 10.3%。
- edit 无 lint guardrail 降到 15.0%。
- 迭代式搜索界面降到 12.0%，甚至差于无搜索的 15.7%，因为 agent 会机械翻遍结果。
- 文件窗口太小 30 行降到 14.3%，整文件显示降到 12.7%，说明 observation 粒度需要匹配 LLM 注意力。
- 使用完整历史而不是压缩上下文降到 15.0%。

行为分析显示，成功轨迹通常先复现或定位，再进入 “edit -> run python/test -> observe -> edit” 循环。51.7% 的完整 SWE-Bench 轨迹至少有一次失败编辑；失败样本中，错误实现或过度特化实现约占 52%，连续编辑失败约占 23.4%。成功通常发生得早，失败往往拖得久且成本更高。

## 局限/适用边界

SWE-agent 的工具箱小而有效，但仍缺少更多软件工程信号，例如静态分析、动态分析、覆盖率、fault localization、测试生成、网页浏览等。

ACI 设计过程主要依赖人工观察轨迹和手工迭代，尚未自动化。论文也只验证了程序化任务，ACI 原则迁移到企业工作流、数据分析、知识库导航等领域还需要进一步研究。

安全方面，SWE-agent 使用 Docker ephemeral containers 隔离执行，但 Docker 不是硬件级隔离。真实部署还需要权限、网络、凭据和资源控制。

## 对 Agent Harness Engineering 的启发

SWE-agent 是 ACI 对软件工程 agent 价值最直接的证据。harness 不应把“终端 + repo”原样暴露给模型，而应提供专门为 LLM 设计的搜索、查看、编辑和测试动作。

Observation 设计和 action 设计同等重要。每个工具返回什么、返回多少、是否带行号、是否展示编辑前后、是否折叠历史，都会改变 agent 的成功率。

guardrail 应是 harness 原语。编辑前 lint、失败不落盘、错误消息结构化、预算用尽自动提交/停止、格式错误要求重试，这些都比单纯 prompt 提醒可靠。

对可组合 harness，SWE-agent 提供了一个强模板：任务生命周期可以拆成定位、查看、编辑、执行、验证、提交；每个阶段都有专用 ACI，并通过事件轨迹采集行为数据，再反过来改进工具和上下文策略。
