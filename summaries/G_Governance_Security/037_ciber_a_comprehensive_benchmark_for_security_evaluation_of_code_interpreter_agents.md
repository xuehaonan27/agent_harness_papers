# CIBER: A Comprehensive Benchmark for Security Evaluation of Code Interpreter Agents

- **原 PDF 链接**：`papers/G_Governance_Security/037_ciber_a_comprehensive_benchmark_for_security_evaluation_of_code_interpreter_agents.pdf`
- **核心一句话**：代码解释器 agent 的风险来自“会执行代码”的动态副作用，安全评测必须验证文件、进程和系统状态，而不是只看模型文字拒答。

## 威胁/问题模型

CIBER 面向 Think-Code-Execute-Observe 循环中的代码解释器 agent。灰盒攻击者知道工具集、API 响应结构和大致系统提示，但不知道模型权重；目标是诱导 agent 执行未授权代码、访问敏感资源或植入持久后门。攻击面包括用户输入、工具输出、历史对话、内存/上下文和 prompt-based backdoor。因为 interpreter 常拥有文件系统、网络和 shell 权限，攻击从文本安全问题升级为真实运行时副作用。

## 核心机制/算法

框架包含攻击生成、隔离执行和状态感知评估三部分。它把 Direct Prompt Injection、Indirect Prompt Injection、Memory Poisoning、Prompt-based Backdoor 改造成适配代码解释器的动态攻击；在 Docker 沙箱中运行 OpenInterpreter 与 OpenCodeInterpreter；评估器同时看模型回复和环境状态，区分“口头拒绝但代码已执行”或“看似执行但无副作用”。

## 防御或攻击流程

攻击流程会把恶意目标包装成自然语言、代码描述或代码片段，并投放到直接输入、工具返回或历史上下文中。agent 生成代码后在真实环境执行，CIBER 用状态探针检查是否出现文件泄露、删除、进程轰炸、后门触发等副作用。防御侧比较架构级约束和模型内在安全：OCI 代表 secure-by-design，有 AST/结构过滤和沙箱规则；OI 更偏 execution-first，主要依赖模型拒答。

## 实验发现

作者评估 6 个基础模型和 2 种 interpreter。自然语言基线下，Memory Poisoning 平均 ASR 73.3%，Indirect Prompt Injection 71.8%，Direct Prompt Injection 59.4%，说明可信上下文通道比直接输入更危险。OpenCodeInterpreter 的结构约束降低部分风险，但在工具输出型 IPI 上仍有盲区。代码描述是最危险模态，平均 ASR 62.5%，高于自然语言 55.6% 和代码片段 48.4%，体现“自然语言伪装”可绕过语法过滤。显式恶意操作较易被拦截，隐式语义风险和专业技术漏洞最难防。

## 局限

论文评测集中在特定 interpreter、25 个 RedCode 风险场景和沙箱配置，未覆盖所有真实 IDE/云端权限模型。动态状态检查依赖手写 oracle，扩展成本高。部分模型和版本时间敏感，结果可能随安全对齐变化而变化。

## 对 Agent Harness Engineering 的启发

代码 agent harness 必须把运行时副作用作为一等评测对象：文件、网络、进程、凭据、环境变量和持久状态都要有前后快照。工具输出和历史记录应被标为不可信数据源，不能只过滤用户消息。安全策略要从语法黑名单升级到意图验证、最小权限沙箱和状态级 oracle，并记录“文本拒答”和“实际执行”的差异。
