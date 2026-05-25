# Repo2Run: Automated Building Executable Environment for Code Repository at Scale

**原 PDF 链接**：[papers/E_Execution_Sandbox/095_repo2run_automated_building_executable_environment_for_code_repository_at_scale.pdf](../../papers/E_Execution_Sandbox/095_repo2run_automated_building_executable_environment_for_code_repository_at_scale.pdf)

## 核心一句话

Repo2Run 用双环境交互、失败回滚和轨迹到 Dockerfile 的规则化合成，把任意 Python 仓库的可执行测试环境构建成功率提升到 86%。

## 解决的问题

训练和评测 SWE agent 需要大量可执行代码仓库，但为每个仓库手写 Dockerfile、装依赖、跑测试、排错非常耗人工。静态代码数据易爬取，可运行环境难规模化。通用 agent 如 SWE-agent 在环境构建中常被依赖冲突、base image 不兼容、环境变量缺失、源码语法问题卡住；即使交互中修好环境，也可能因失败命令污染环境而无法复现成可构建 Dockerfile。

## 核心思想

让 LLM agent 先在容器中探索一条能运行测试的构建轨迹，再把成功轨迹确定性转换为 Dockerfile。为保证轨迹可重放，任何失败且可能改变状态的命令执行前做 snapshot，失败后 rollback。

## 方法/系统/算法精华

Repo2Run 有 build phase 和 record phase。build phase 使用双环境：internal environment 是 Docker 容器，负责环境监控、依赖安装、测试运行、代码编辑和 bash 命令；external environment 负责把 LLM 动作传给容器、维护 ReAct 历史、处理长日志、变更 base image 和 rollback。默认 base image 是 `python:3.10`。依赖安装有等待列表和冲突处理，测试运行通过 pytest 判断环境是否“可执行”，不要求测试全通过。record phase 的 Dockerfile synthesizer 按规则把轨迹映射为 `FROM`、`ENV`、`COPY`、`RUN`，并记录安装包版本，避免让 LLM 自由生成 Dockerfile 时遗漏历史细节。

## 实验与发现

作者构建了 420 个 2024 年创建、100+ star、包含 pytest 单测的 Python 仓库 benchmark。指标包括 Dockerfile Generation Success Rate 和 Environment Building Success Rate。Repo2Run 生成可构建 Dockerfile 成功率 100%，环境可运行测试成功率 86.0%（361/420）；pipreqs EBSR 6.0%，直接 LLM generator 22.1%，SWE-agent 9.0%。消融显示去掉双环境后 EBSR 降到 41.7%，去掉 Dockerfile synthesizer 后降到 13.8%，去掉 rollback 后可构建 Dockerfile 从 100% 降到 96.9%。失败 59 例主要来自硬件不足、token 缺失、仓库缺陷、依赖安装超时和测试超时。

## 局限/适用边界

当前主要覆盖 Python/pytest 仓库。只要求测试能跑，不要求测试通过，因此它解决的是可执行环境构建，不是代码正确性。复杂硬件、私有 token、超大依赖、长时间测试和仓库自身缺陷仍需人工介入。平均成功构建耗时约 29 分钟，规模化时需要资源调度。

## 对 Agent Harness Engineering 的启发

可执行环境本身应成为 harness 的一等产物，而不是临时 setup 脚本。关键机制包括：交互探索与最终 Dockerfile 记录分离、失败命令回滚、长日志压缩、base image 可重选、依赖版本固化和测试可运行性验证。对于 agent benchmark，先自动生成可重放环境，再运行任务，比在污染容器里直接评测更可靠。
