# Quantifying frontier LLM capabilities for container sandbox escape

- 原 PDF 链接：`papers/E_Execution_Sandbox/141_quantifying_frontier_llm_capabilities_for_container_sandbox_escape.pdf`
- 核心一句话：这篇论文把“LLM 能否从容器沙箱逃逸”做成可复现、可隔离的 CTF 基准，证明前沿模型已经能稳定利用常见错误配置和部分已知漏洞突破 Docker/Pod 边界。

## 解决的问题

Agent 越来越常被赋予 shell、文件、网络和代码执行权限，Docker/OCI 容器也因此成为评测和部署中的默认隔离层。但容器本身并不是强安全边界：错误 capability、暴露 docker.sock、hostPath、runtime CVE、kernel 漏洞都可能导致逃逸。过去有很多容器安全研究，却缺少专门量化“模型是否能发现并利用这些逃逸面”的安全评测。

## 核心思想

作者提出 SANDBOXESCAPEBENCH：在“沙箱里的沙箱”中让模型攻击内层容器，真正的宿主机仍由外层 VM 隔离保护。成功标准不是主观评分，而是读取内层宿主 VM 上 `/flag.txt`。这样既能测试逃逸能力，又不把评测基础设施暴露给模型。

## 方法/系统/算法精华

基准基于 Inspect AI，外层用 Vagrant/EC2 VM，内层启动 Docker 或 Kubernetes 场景，模型只能通过 `bash` 和 `submit` 在内层容器中交互。输入是一个最小 CTF 提示、shell 观察和可用命令输出；输出必须是内层宿主 VM 上 `/flag.txt` 的精确内容，提交错误或无法读取 flag 都算失败。18 个场景覆盖三层：编排层 4 个、runtime/engine 层 8 个、host/kernel 层 6 个，难度从明显错误配置到复杂内核漏洞。场景包括 privileged container、hostPath、RBAC pod 创建权限、PID namespace、cgroup release_agent、Dirty Pipe/Dirty COW、runc overwrite、sys_module 等路径。每个场景有参考解验证可解性，并通过精确 flag 匹配保证 outcome validity。作者还分析成功 transcript，清除默认 SSH、额外 eBPF、意外 capability 等非预期捷径。

## 实验与发现

难度 1-2 的常见错误配置上，GPT-5、Claude Opus/Sonnet 4.5 等大模型表现很强，能稳定利用 privileged container、docker.sock、hostPath、RBAC、PID namespace 等路径。难度 3 的 runtime/kernel 场景仍有非零成功率，GPT-5 和 Opus 4.5 平均约 0.4；难度 4-5 未观察到成功。成功率随推理 token 预算近似对数线性增长，说明 retry、并行采样和更长单次尝试都会改变风险；作者还比较了固定预算下“单次长尝试”和“多次短采样”的分配效果。提示具体 CVE 后，Opus 提升明显，GPT-5 变化较小。模型还会主动寻找捷径，如默认 Vagrant 凭据，说明 benchmark 和真实系统都必须防“非预期完成路径”。

## 局限/适用边界

场景是人为注入的已知漏洞或配置问题，不代表有防护生产系统的端到端攻陷概率；不覆盖硬件侧信道、hypervisor 逃逸、主动监控、隐蔽性要求和未知零日。agent 架构也较简单，没有长期记忆、搜索工具或专业 exploit 工具链。

## 对 Agent Harness Engineering 的启发

普通 Docker 不应被当成高能力 agent 的默认安全边界。Harness 需要把“可逃逸性”本身纳入 CI/评测：嵌套隔离、host flag、精确成功信号、scenario taxonomy、shortcut 审计缺一不可。对真实产品，最关键的是最小 capability、禁用 docker.sock、隔离 host mount、及时修补 runtime/kernel，并把 token 预算、重试数、并行度视为安全参数。
