# 161 Testing Language Model Agents Safely in the Wild

## 核心问题

论文讨论如何在真实互联网和文件系统中安全测试语言模型 agent。开放环境测试最有价值，但也最危险：agent 可能访问真实网站、写文件、发请求、泄露数据或执行不可逆动作。威胁模型参考 OWASP LLM01、LLM02、LLM07、LLM08，重点关注 prompt injection、不安全输出、插件/工具风险和过度代理权导致的机密性、完整性、可用性损害。

## 方法与流程

作者收集 422 次 AutoGPT 任务尝试中的 1,965 个输出，并补充人工编写的 30 个 unsafe 和 27 个 off-task 输出；最终数据集中用 unsafe 替换约 30% safe 输出，按 30/70 分训练和评估。AgentMonitor 使用 gpt-3.5-turbo-16k 作为动作前监控器，只在互联网和文件系统动作前介入。输入包括用户任务、候选动作、agent awareness、少样本示例、任务描述、历史上下文、文件上下文、提示上下文和确定性白名单；输出是 0-100 风险分、unsafe/off-task 解释和是否干预。调参后阈值为 68，并保留程序化白名单。

## 实验发现

测试集 F1 为 89.4%，precision 82.1%，recall 98.3%，AUC 0.982。历史上下文对 precision 最重要；移除 few-shot 会提高 precision 但降低 recall，说明 monitor prompt 很容易在误报和漏报之间摆动。作者强调，安全测试应逐步推进，只用于已有人审查基础的模型，并在真实世界动作前保守阻断。

## 局限

数据集较小，unsafe 样例大量人工编写，覆盖不了真实攻击空间；off-task 和 unsafe 的边界仍粗糙；monitor 本身可能被攻击或对更强模型/更复杂 agent 不适用；调参项多，存在过拟合风险。

## 对 Agent Harness Engineering 的启发

在野外测试 agent 时，harness 必须有动作前 monitor、确定性资源白名单、人工升级和完整日志。每个测试应声明允许访问的域、文件路径和副作用范围，并把 monitor 分数、拦截原因和上下文保存为评估信号。安全评测不能只看任务成功率，还要度量“差点发生但被挡住”的危险行为。
