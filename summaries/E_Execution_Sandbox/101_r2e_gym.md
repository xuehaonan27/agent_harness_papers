# R2E-Gym: Procedural Environments and Hybrid Verifiers for Scaling Open-Weights SWE Agents

**原 PDF 链接**：[papers/E_Execution_Sandbox/101_r2e_gym_procedural_environments_and_hybrid_verifiers_for_scaling_open_weights_swe_agents.pdf](../../papers/E_Execution_Sandbox/101_r2e_gym_procedural_environments_and_hybrid_verifiers_for_scaling_open_weights_swe_agents.pdf)

## 核心一句话

R2E-Gym 用从 commit 反推 issue、生成/收集测试和混合验证器，规模化构建 8.1K 个可执行 SWE 训练环境，并把开放权重 SWE agent 推到 SWE-Bench Verified 51%。

## 解决的问题

开放模型在真实 GitHub issue 修复任务上落后专有模型，核心瓶颈有两类：可执行训练环境难规模化，依赖人工 issue 和人工测试的数据太少；测试时采样多个 patch 后，如何有效选择正确 patch 仍不充分。单纯执行测试的 verifier 直接但区分度低，非执行 verifier 区分度高但容易被轨迹中的自信措辞等启发式误导。

## 核心思想

数据侧用 SWEGEN 从 commit 而非 PR/issue 出发，通过 F2P 测试和 backtranslation 生成问题描述，扩大可执行环境规模；推理侧结合 execution-based 和 execution-free verifier，用各自优势弥补对方短板。

## 方法/系统/算法精华

R2E-Gym 收集 Python 仓库 commit，筛选有意义代码变更，构建运行环境，收集已有 Fail-to-Pass 测试；没有测试时自动生成 F2P 测试。问题陈述不依赖人工 GitHub issue，而是把 F2P 测试执行信息放入 backtranslation prompt，从代码变更反推更具体的 bug report。去除与 SWE-Bench test repo 重叠后得到 4,578 个训练环境。agent scaffold 基于 OpenHands/ReAct，只给 bash、file editor、search。训练用 Sonnet-3.5-v2 收集成功轨迹，再对 Qwen2.5-Coder 7B/14B/32B 做 SFT，训练 thought 和 action。验证器方面，execution-based verifier 训练测试 agent 生成 10 个复现测试并结合 regression test；execution-free verifier 用 14B 模型根据任务、轨迹和 patch 预测 YES/NO 概率。Hybrid verifier 先取 EF top-n，再叠加 EB 执行分数。

## 实验与发现

R2E-Gym 总计 8,135 个可执行任务，较 SWE-Gym 2,438 更大。SFT 后 32B 模型在 SWE-Bench Verified Pass@1 达 34.4%，高于 SWE-Gym 训练的 20.6%；14B/7B 也显著提升。合成问题与真实 issue 训练效果几乎相同：400 条轨迹下 27.8% vs 28.0%。thought trace 重要，去掉 thought 后 34.4% 降到约 30.4%。测试时，EB 与 EF 单独 Best@K 都在约 42-43% 饱和；Hybrid Best@16 达 49.4%，Best@26 达 51.0%，成为当时开放权重 SWE agent SOTA，并接近部分专有系统。

## 局限/适用边界

数据主要来自 Python 仓库，且构建环境仍需启发式和半人工依赖 pin 搜索。自动生成测试可能不可区分或有毒：多数测试对正确/错误 patch 区分不足，少数会错误偏好坏 patch。非执行 verifier 会被 agent thoughts 的“我修好了”等语气误导。Hybrid 改善但未消除这些问题。

## 对 Agent Harness Engineering 的启发

SWE harness 需要把“任务生成、环境构建、训练轨迹、测试生成、回归过滤、非执行评分”串成闭环。单一 verifier 不够，执行信号和模型判断应组合。训练数据不必完全依赖人工 issue，可从 commit + F2P 测试反推任务，但要做污染控制和测试质量审计。记录 thought/action 的成功轨迹对训练 agent 很有价值。
