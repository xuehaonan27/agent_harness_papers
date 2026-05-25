# SWE-bench: Can Language Models Resolve Real-World GitHub Issues?

## 原 PDF 链接

https://arxiv.org/pdf/2310.06770

## 核心一句话

SWE-bench 用真实 GitHub issue、真实代码库和真实测试验证补丁，证明仓库级软件修复远比短代码生成 benchmark 更接近 agent 能力边界。

## 解决的问题/评测对象

论文构建 repository-level code editing benchmark，评测语言模型能否根据 issue 描述修改真实 Python 项目代码并通过相关测试。

## 核心思想

真实软件工程任务需要定位文件、理解跨函数/跨文件依赖、生成可应用 patch，并保持已有行为。相比 HumanEval 等短题，GitHub issue + PR + test 的开源协作流程天然提供任务、参考修复和可执行判定。

## 方法/指标/基准设计精华

- 构建流程三阶段：从 12 个热门 Python 仓库抓取约 90,000 个 PR；筛选“解决 issue 且修改测试”的 merged PR；执行过滤，先应用 PR 的测试改动并在修复前后运行测试，要求安装成功、PR 前至少一个 fail-to-pass test、PR 后测试通过。
- 最终 SWE-bench 含 2,294 个任务；SWE-bench Lite 含 300 个任务；另发布 SWE-bench-train，约 19,000 个来自 37 个非评测仓库的训练实例，以降低数据污染风险。
- 输入：issue text + codebase snapshot（实际 baseline 需检索部分文件）+ patch 格式说明；论文 baseline 比较 BM25 retrieval、oracle retrieval（提供 gold patch 修改文件）和 oracle-collapsed（只保留 gold 修改行附近窗口）。
- 输出：统一 diff/patch；用 `patch`/`git apply` 应用后运行任务相关 unit/system tests。
- 主指标：`% Resolved`，即 patch 成功应用且所有相关测试通过。细分可看 apply rate、fail-to-pass（F2P）和 pass-to-pass（P2P）测试结果。

## 实验与发现

BM25 检索下模型整体很弱：Claude 2 仅解决 1.96% 任务；后续表中 Claude 3 Opus 为 3.79%。BM25 在 27k token 上下文下约 40% 实例能覆盖 oracle 文件的超集，但也有近半实例一个 oracle 文件都没取到。Oracle 检索（给出 gold patch 修改文件）能提升但仍低：Claude 2 约 4.8%；oracle-collapsed（只保留 gold 修改行附近 ±15 行）进一步到 5.93%，说明代码定位和长上下文噪声是核心瓶颈。BM25 随上下文上限提高能覆盖更多 oracle 文件，但模型性能反而下降，显示更多上下文会干扰定位。按 PR 时间切分，2023 前后性能差异不大，说明直接“背新版本代码”不是主要成功来源。模型生成 patch 通常比 gold patch 更短、更少跨文件，且常不够全面；成功应用的模型 patch 平均编辑文件数也低于 gold patch。

## 局限/适用边界

任务全是 Python，不能代表所有软件工程。单纯通过测试不保证补丁可维护、完整或符合人类意图；测试覆盖不足会产生偶然通过。公开 GitHub 数据存在潜在预训练污染。issue 中少量图片/外链需要多模态或浏览能力。baseline 的检索策略强烈影响最终分数。

## 对 Agent Harness Engineering 的启发

代码 agent 评测应采用可执行环境和真实回归测试，并同时报告 apply、F2P、P2P、resolved、regression 等细粒度状态。Harness 要把检索、编辑、测试执行分开记录，固定容器和依赖版本，并避免只用最终 resolved 掩盖“补丁可应用但破坏旧行为”的风险。
