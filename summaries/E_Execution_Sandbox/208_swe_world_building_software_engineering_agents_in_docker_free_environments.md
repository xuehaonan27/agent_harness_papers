# SWE-World: Building Software Engineering Agents in Docker-Free Environments

- 原 PDF 链接：`papers/E_Execution_Sandbox/208_swe_world_building_software_engineering_agents_in_docker_free_environments.pdf`
- 核心一句话：SWE-World 用 LLM 学到的执行反馈模型和奖励模型替代 Docker 中的代码运行与测试，从而在无 Docker 环境中训练、评估和扩展 SWE agent。

## 解决的问题

软件工程 agent 通常依赖 Docker 构建完整仓库环境，运行复现脚本、单元测试和最终验证。这个范式真实但很重：镜像构建脆弱、依赖解析复杂、存储和并发成本高，许多 GitHub PR/issue 因不可构建被丢弃，RL rollout 和 test-time scaling 也被昂贵执行反馈卡住。

## 核心思想

论文观察到 SWE 交互中的动作可以分层：文件浏览、grep、编辑等操作只需要确定性文件系统 sandbox；真正昂贵的是 repo-specific execution，比如 `pytest`、`python reproduce.py`。SWE-World 保留轻量 sandbox 处理文件状态，把执行命令交给 SWE-World Transition Model（SWT）预测 stdout/stderr/exit code，把最终测试交给 SWE-World Reward Model（SWR）生成测试报告和二值 reward。

## 方法/系统/算法精华

SWT/SWR 都用真实 Docker rollout 数据训练。SWT 上下文包含问题描述、初始分析、隐藏 gold patch、当前 agent patch 和待模拟命令相关代码；输出结构化执行反馈。SWR 上下文额外包含 FAIL_TO_PASS 与 PASS_TO_PASS 测试，像虚拟 test runner 一样先生成测试报告再给 reward。作者还用反向推理蒸馏补 CoT：给强模型输入上下文和真实 Docker 输出，让它生成到该输出的推理过程，再训练 SWT/SWR。训练 agent 时，R2E-Gym scaffold 只接 SWE-World 后端：SFT 用 SWR 过滤成功轨迹，RL rollout 用 SWT 反馈、SWR 给终奖，TTS 用 SWR 多次评估候选 patch 并选高分。

## 实验与发现

在 SWE-bench Verified 上，Qwen2.5-Coder-32B 从原始 6.2% 提升到 Docker-free SFT 的 52.0%，RL 后 55.0%，SWR TTS@8 达 68.2%。SWT-72B 替代 Docker 做 step feedback 时，固定 agent 的 resolve rate 达 60.2%，优于通用 LLM 模拟。SWR-72B 对 Docker ground truth 的 reward 判断 accuracy 0.770、precision 0.780。用 SWE-World 生成的 5.7K SFT 轨迹训练，resolve rate 52.2%，略高于同规模 Docker 轨迹 51.4%；混合两者达 53.8%。

## 局限/适用边界

SWE-World 是执行模拟，不是强语义等价的真实运行时。它依赖 gold patch、测试内容和历史 Docker 数据训练，可能在分布外仓库、复杂依赖副作用、长交互噪声中失真。最终论文仍用 Docker 做基准验证；因此它更适合作为训练/筛选/排序加速器，而不是完全替代生产级 correctness oracle。

## 对 Agent Harness Engineering 的启发

Harness 可以把环境拆成 deterministic state manager 和 learned execution oracle。真实执行昂贵时，不必全量模拟系统，只需模拟 agent 最需要的反馈面：命令输出、测试报告、最终 reward。SWR 这种“生成可读测试报告再给分”的 verifier 比黑盒 yes/no 更适合 TTS 和 RL，但必须防 reward hacking，CoT/结构化报告/真实执行抽检都很关键。
