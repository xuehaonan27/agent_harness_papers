# QSAF: A Novel Mitigation Framework for Cognitive Degradation in Agentic AI

- **原 PDF 链接**：`papers/G_Governance_Security/036_qsaf_a_novel_mitigation_framework_for_cognitive_degradation_in_agentic_ai.pdf`
- **核心一句话**：Agent 的安全失败不只来自外部 prompt injection，也可能来自记忆饥饿、上下文淹没、规划递归和输出抑制等内部“认知退化”链式故障。

## 威胁/问题模型

论文提出 Cognitive Degradation 作为 agentic AI 的新漏洞类：攻击者或异常负载通过 token flood、API/tool 过载、memory poisoning、planner loop、延迟漂移等方式，让 agent 的感知、记忆、规划、工具执行和输出模块逐步失效。攻击面是长上下文、多轮规划、向量记忆、工具链、跨会话写入和输出健康状态；传统输入过滤和输出审核很难发现这种渐进漂移。

## 核心机制/算法

QSAF Domain 10 把退化建模为六阶段生命周期：Trigger Injection、Resource Starvation、Behavioral Drift、Memory Entrenchment、Functional Override、Systemic Collapse/Takeover。框架把 agent 拆成五个认知子系统，并部署七个运行时控制：资源饥饿检测、token/context 饱和检测、输出抑制监控、planner loop 检测、角色/功能覆盖恢复、疲劳/熵漂移检测、饥饿状态下的记忆完整性保护。

## 防御或攻击流程

攻击流程通常从注入异常负载或不稳定输入开始，诱发 memory/API 超时或 planner 死循环；agent 为补偿缺失上下文而跳步、幻觉或重复；错误结果被写入长期记忆后形成跨会话污染；最后出现角色漂移、空输出、错误完成信号或工具误用。防御流程是在每个子系统上收集延迟、token 压力、重复度、输出缺失和记忆写入信号，由生命周期监控器映射到退化阶段，再触发 fallback、截断、隔离、重试、角色重置或记忆 quarantine。

## 实验发现

作者报告在五类平台/模型上用 400+ prompts 观察到多种模式：Mixtral 和 LLaMA3 易受上下文淹没；ChatGPT/Mixtral 在工具饥饿和输出抑制下可能误报完成；LLaMA3 出现无限 planner loop；Claude/Mixtral 存在跨会话幻觉记忆；Claude 对延迟漂移和延迟角色覆盖敏感。论文给出若干案例，说明退化不是单点失败，而是生命周期型风险。

## 局限

论文更像框架和测试报告，实验可复现性、数据集开放性、统计检验和基线比较不足。退化检测中的“漂移”“疲劳”“角色覆盖”定义较主观，可能产生误报。控制层是否能在高吞吐生产环境中低延迟运行仍未验证，多 agent 级联也主要作为未来工作。

## 对 Agent Harness Engineering 的启发

Harness 不能只断言“模型回答是否安全”，还要监控 agent 运行健康：上下文预算、工具延迟、planner 递归深度、空输出、记忆写入来源和跨会话复用。安全边界应包括失败态处理：超时是否停止、记忆是否隔离、工具失败是否被标记、角色是否可恢复。对于长期任务，建议把退化阶段和触发的 fallback 写入 trace，作为审计和回归测试指标。
