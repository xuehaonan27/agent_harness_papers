# GPTCache: An Open-source Semantic Cache for LLM Applications

**原 PDF 链接**：[038_gptcache_an_open_source_semantic_cache_for_llm_applications_enabling_faster_answers_and_cost_sa.pdf](../../papers/O_Observability_Operations/038_gptcache_an_open_source_semantic_cache_for_llm_applications_enabling_faster_answers_and_cost_sa.pdf)

## 核心一句话

GPTCache 把传统精确缓存扩展为语义缓存：相似问题可以复用历史 LLM 响应，从而降低延迟和 API 成本。

## 解决的问题

LLM 应用的调用成本和响应延迟很高，且很多业务场景存在大量语义相近请求。传统 key-value cache 只能命中完全相同输入，无法处理同义改写、近似问题或多轮助手里常见的自然语言变体。

## 核心思想

系统在 LLM 前放置一层可插拔缓存。新请求进入后先做预处理与向量化，再用相似度检索寻找历史请求；若相似度超过阈值，则直接返回缓存响应，否则调用 LLM 并把新问答写入缓存。

## 方法/系统/算法精华

GPTCache 的输入是一次 LLM 请求及其上下文，输出要么是历史缓存响应，要么是新调用 LLM 后写入缓存的响应。流水线包括 Adapter、Pre-processor、Embedding Generator、Cache Manager、Similarity Evaluator 和 Post-processor。Adapter 把不同 LLM API 请求转换成统一缓存协议；Pre-processor 可去掉无关 prompt/格式字段，避免长模板淹没真正语义；Embedding Generator 将查询映射到向量空间；Cache Manager 同时维护标量存储、向量索引和淘汰管理，并用同一 id 关联 query/response、向量和过期策略；Similarity Evaluator 先取 Top-K 候选再判定是否过阈值；Post-processor 返回最相似响应或按 temperature 做响应随机化。论文强调该框架不是单一算法，而是可替换组件组合：embedding 服务/本地模型、向量库、距离函数、cross-encoder/reranker、LRU/FIFO 淘汰都可面向领域定制。

## 实验与发现

论文用网页抓取文本构造 30,000 对正样本，并加入相反语义/无关语义句对测试缓存命中。评估指标不是最终问答正确率，而是 Cache Hit、Cache Miss、Positive Hits、Negative Hits 和 Hit Latency。阈值 0.7 时，正样本查询 1,000 条得到 876 次命中、837 次正命中、39 次负命中，命中延迟约 0.20 秒；正负混合查询中 1,160 条得到 570 次命中、549 次正命中、21 次负命中，命中延迟约 0.17 秒。论文还报告在命中情况下缓存响应约 0.3 秒，而直接调用 ChatGPT 平均约 3 秒，整体可获得 2 到 10 倍响应加速。成本收益高度依赖命中率，适合内部知识问答、客服机器人、相似用户群体和重复查询高的应用。

## 局限/适用边界

语义缓存会引入错误命中和漏命中：阈值太松会返回不适配答案，阈值太严则命中率不足。论文特别指出 embedding 模型通常为搜索优化，可能把“语义相反但表面相似”的句子排得很近，这在搜索可接受，在缓存中会直接造成错误答案。对于长 prompt、强实时、强个性化或每次上下文都高度不同的任务，缓存收益有限。缓存内容还涉及隐私、过期和安全问题，不能无条件跨用户、跨权限或跨模型版本复用历史响应。

## 对 Agent Harness Engineering 的启发

Agent harness 的成本控制不能只靠换便宜模型，还应在调用层加入语义缓存、命中解释、失效策略和安全过滤。对工具调用、规划步骤、RAG 子查询等重复子任务，缓存应记录输入上下文、模型版本、工具版本和权限边界，避免跨用户或跨权限复用造成数据泄漏。
