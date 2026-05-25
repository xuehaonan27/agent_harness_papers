# Taming Uncertainty via Automation: Observing, Analyzing and Optimizing Agentic AI Systems

**原 PDF 链接**：[156_taming_uncertainty_via_automation_observing_analyzing_and_opti_mizing_agentic_ai_systems.pdf](../../papers/O_Observability_Operations/156_taming_uncertainty_via_automation_observing_analyzing_and_opti_mizing_agentic_ai_systems.pdf)

## 核心一句话

这篇立场论文把 AgentOps 定义为一套自动化运维闭环，用观测、分析、根因定位和优化来驯服 agent 系统的不确定性。

## 解决的问题

Agentic AI 的不确定性来自概率推理、动态工具、长期记忆、开放环境和非固定执行路径。传统 DevOps/AIOps 偏向确定性服务指标，无法解释 agent 为什么偏航、何时需要干预、如何持续改进。

## 核心思想

论文主张不要试图消灭不确定性，而要通过自动化操作把它可见化、可度量化、可干预化。AgentOps 应成为 agent 系统的运行层，连接开发者、测试者、SRE 和业务用户。

## 方法/系统/算法精华

文中提出六阶段流程：Observe Behavior、Collect Metrics、Detect Issues、Identify Root Causes、Optimize Recommendations、Automate Operations。输入是 agent 运行时的 prompt、上下文、工具调用、模型响应、记忆读写、环境状态、用户反馈和业务结果；输出是指标、异常、根因、优化建议和可自动执行的运维动作。Observe 记录任务流、动态工具、生成代码、反馈环和状态变化；Collect Metrics 把原始 trace 转成开发/测试/运维/业务视角指标，例如 tool-call frequency、token/cost/latency、coverage、golden trace deviation、issue rate、ROI 和客户满意度；Detect 识别失败模式、漂移、异常调用、性能退化和安全事件；Root Cause 把问题归因到 prompt 歧义、模型误解、工具协议、检索缺失、权限、编排或用户输入；Optimize 给出 prompt、模型路由、缓存、工具选择、检索和策略建议；Automate 将模型切换、prompt 更新、缓存复用、回滚和自愈变成受权限控制的操作。

## 实验与发现

论文以框架和愿景为主，不是单一 benchmark 论文，因此没有报告统一数据集或定量 SOTA。它用 AgentOps 自动化管线说明 agent 运维应覆盖开发者、测试者、SRE 和业务用户，并强调 OpenTelemetry 可承载 logs/traces/metrics，MCP 可标准化工具接入，UIM 可帮助描述用户界面交互。未来方向包括跨框架 instrumentation、图分析根因定位、自动化评估、自愈执行和 agent 行为的长期漂移监控。

## 局限/适用边界

作为愿景论文，缺少统一实现、数据集和大规模定量评测。其有效性取决于事件标准、指标定义、跨框架 trace schema 和自动修复策略能否在真实企业系统中落地。过度自动化也可能把错误修复传播得更快，因此 automate operations 需要权限边界、灰度发布、回滚和人工审批。

## 对 Agent Harness Engineering 的启发

Harness 应设计成运维闭环，而不是简单的 prompt runner。每次运行都要产生日志、指标、trace、评估结果和改进建议；同时把自动修复限制在明确权限与回滚边界内。AgentOps 的核心是让不确定行为被系统性管理。
