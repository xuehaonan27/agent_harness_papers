# Fault-Tolerant Sandboxing for AI Coding Agents: A Transactional Approach to Safe Autonomous Execution

- 原 PDF 链接：`papers/E_Execution_Sandbox/237_fault_tolerant_sandboxing_for_ai_coding_agents_a_transactional_approach_to_safe_autonomous_exec.pdf`
- 核心一句话：这篇论文把 AI 编程 agent 的每个工具调用包装成事务，用命令策略拦截和文件系统快照回滚在低于容器重启成本的开销下保证状态一致性。

## 解决的问题

自治编程 agent 会直接执行 shell 命令，可能产生破坏性操作、半失败安装、依赖污染和不一致工作区。Docker/VM 隔离强但每步启动和编排重；商业 CLI 更偏人机交互安全，常要求登录确认，不适合 headless agent 循环。作者希望在轻量本地执行和重型隔离之间找到一个可自动化、可恢复的中间层。

## 核心思想

把每次 tool call 看成数据库事务：如果命令安全且成功，提交状态变化；如果失败或触犯策略，回滚到执行前状态。安全不只靠“隔离”，还靠 atomicity：agent 不能把环境留在半修改、半损坏的中间态。

## 方法/系统/算法精华

系统有两层：pre-execution policy engine 和 transactional filesystem checkpoint。输入是 agent 发出的 shell/tool 命令和当前项目目录状态，输出是命令 stdout/stderr、策略拒绝信息，或提交/回滚后的文件系统状态。策略把命令分成三类：白名单只读/低风险命令直接执行，如 `ls`、`git status`；黑名单破坏性命令立即阻断，如递归删除或系统级擦除；不确定的状态修改命令先创建快照，再执行，成功则丢弃快照，失败则 restore。形式化上，tool call 从状态 `St` 映射到 `St+1`，事务 wrapper 保证失败时 `St+1 = St`。原型用 Python context manager 实现 try/catch/rollback，当前快照用 `shutil` 复制工作区；测试床是 Proxmox VE 9.0，agent 在 LXC，推理服务在独立 VM，网络用 EVPN/VXLAN 隔离，存储底层是 ZFS-backed volume 以便未来替换为真实快照。模型侧使用 Minimind-MoE 和 nano-vllm，强调 SLM 的低延迟、隐私和固定成本。

## 实验与发现

测试项目约 250MB，包含安全、破坏性、状态损坏和有效修改场景。作者显式测试四类结果：safe command 应 bypass 快照并成功；destructive command 应被 policy 拒绝；会造成依赖冲突或语法损坏的命令应执行后回滚；有效编辑应提交。结果显示黑名单命令 100% 拦截，失败状态 100% 回滚，有效修改 100% 提交。性能上，直接执行 `pip install` 平均 4.69s，事务原型 6.51s，约增加 1.82s、14.5% 开销，主要来自复制工作区。对比 Gemini CLI sandbox，headless 自动化 100% 因交互式 “Sign in” 失败，说明商业工具安全假设偏 human-in-the-loop。

## 局限/适用边界

当前事务只覆盖本地文件系统状态，不能撤销邮件发送、云资源创建、网络配置变更等外部副作用。`shutil` 复制对大仓库开销明显，未来需 ZFS/Btrfs snapshot 或增量快照。策略分类较粗，SLM 遇到 policy violation 可能重复尝试，需要 sandbox-aware prompting 和更好的反馈学习。

## 对 Agent Harness Engineering 的启发

每次工具调用都应有风险分级、快照、提交和回滚语义。对 coding harness，轻量事务层比“每步新容器”更适合高频循环；对外部 API，则必须扩展为 Saga/补偿事务，为每个允许的 API 定义 inverse action。安全拒绝也应作为训练信号，帮助 agent 学会把 policy error 当作边界条件而非语法错误。
