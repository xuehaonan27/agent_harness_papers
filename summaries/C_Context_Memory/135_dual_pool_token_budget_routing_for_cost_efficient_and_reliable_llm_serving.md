# Dual-Pool Token-Budget Routing for Cost-Efficient and Reliable LLM Serving

- 原 PDF：[`papers/C_Context_Memory/135_dual_pool_token_budget_routing_for_cost_efficient_and_reliable_llm_serving.pdf`](../../papers/C_Context_Memory/135_dual_pool_token_budget_routing_for_cost_efficient_and_reliable_llm_serving.pdf)

## 核心一句话

双池 token 预算路由把同质 vLLM fleet 切成短上下文高吞吐池和长上下文高容量池，用在线校准的总 token 预算分流请求，从而同时降低 GPU 成本、KV-cache 失败和尾延迟。

## 解决的问题

生产 vLLM 往往按最坏上下文长度配置所有实例，例如 64K；但真实流量中 80%-95% 是短请求。这样每个短请求也占用按长上下文预留的 KV-cache 容量，导致并发低、GPU 浪费、OOM、preemption、请求拒绝和长 prefill 阻塞短请求。chunked prefill 只缓解计算调度，不改变完整序列 KV-cache 预留。

## 核心思想

根因是“静态配置”和“真实流量分布”不匹配。将 fleet 分为 `Ps` 短池和 `Pl` 长池：短池使用小 `max_model_len` 获得更高并发，长池保持原始大窗口兜底。路由依据不是 prompt 长度，而是 `Ltotal = Lin + max_output_tokens`，避免短 prompt 长输出被错送短池。

## 方法/算法精华

路由器不调用 tokenizer，而是用字节数除以按类别在线估计的 bytes-per-token 比率：`Ltotal = ceil(|r| / c_k) + max_output_tokens`。`c_k` 通过响应中的 `usage.prompt_tokens` 做 EMA 更新，默认 `c0=4.0`，并用 `c_route = c_k - gamma * sigma_k` 做保守估计。类别可区分英文、代码、CJK、混合文本，因为不同文本 token fertility 差异大。

调度流程是 O(1)：先做硬容量检查，超过短池能力的直接去长池；再按 `Bshort` 阈值分流；如果首选池过载且备用池可承载，则 spillover；最后再做安全检查。论文还给出成本模型：节省约等于 `alpha * (1 - 1/rho)`，其中 alpha 是短请求比例，rho 是短池相对长池的吞吐增益。

## 实验与发现

实验使用 Azure LLM Inference Dataset 与 LMSYS-Chat-1M 派生 100K 请求 trace，模拟 Llama-3-70B-Instruct 在 A100-80GB、TP=2 上服务。配置中 65K 池每实例约 16 并发、2.8 req/s；8K 短池约 128 并发、11.2 req/s。

在 1000 req/s 下，Azure trace GPU 数从 358 降到 208，节省 41.9%；LMSYS 从 358 降到 246，节省 31.3%。Azure 年化节省估算约 286 万美元。可靠性方面，整体 preemption 从 47.3‰ 降到 8.7‰，约 5.4 倍改善，OOM 也约 5.3 倍下降。延迟方面，P50 TTFT 从 0.42s 降到 0.28s，P99 TTFT 从 1.82s 降到 1.71s。EMA 在每类约 50 个样本后误差低于 3.5%，错路由低于 1%。阈值 4K-16K 均能保留大部分收益，8K 是稳健默认值。

## 局限/适用边界

结果主要来自离散事件模拟和 trace 驱动评估，实际部署还会受 autoscaling、模型混部、网络、租户隔离和 SLO 策略影响。成本公式更适合快速估算上界，精确容量仍需仿真或压测。双池对短长分布明显的流量收益最大；若所有请求都接近同一长度，收益会变小。

## 对 Agent Harness Engineering 的启发

Agent Harness 的上下文管理不只在 prompt 层，也在 serving 层。任务进入 harness 时应提前估算总 token 预算，并把预算传给模型选择、池路由、并发控制和降级策略。监控重点不应只有 GPU 利用率，还应包括 preemption rate、OOM、rejection、TTFT/TPOT、短池溢出率和估算误差。对于 agent 工作流，规划、检索、工具结果和最终回答都应声明 token envelope，才能做可靠成本控制。
