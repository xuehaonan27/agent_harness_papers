# SkillRouter: Skill Routing for LLM Agents at Scale

## 原 PDF 链接
https://arxiv.org/pdf/2603.22455

## 核心一句话
SkillRouter 证明在约 80K 技能库中，技能实现 body 是路由的关键信号；基于 full-text 的 0.6B encoder + 0.6B reranker 以更低延迟达到比 16B base pipeline 更高的 top-1 skill routing 准确率。

## 解决的问题/问题模型
当 agent skill registry 增长到数万条时，不能把所有 skill 注入上下文，必须先路由。现实系统常采用 progressive disclosure：路由或 agent 只看 name/description，隐藏实现 body。论文研究 large-pool、high-overlap skill routing：给定任务 query，从约 80K skills 中找出完成任务所需技能集合。

## 核心思想
对高度重叠的技能池，metadata 不足以区分功能细节；full implementation body 提供决定性路由信号。路由器可以读取 full text，即使下游 agent 只消费 name/description。系统采用标准 retrieve-and-rerank，但训练要适配同质技能池中的 near-duplicate 和细粒度竞争。

## 方法/系统/算法精华
- Benchmark 来自 SkillsBench，起始 87 个任务，排除 12 个只有通用文件类型技能的任务，保留 75 个 core queries：24 个单技能、51 个多技能。
- Easy pool 有 78,361 个候选技能；Hard pool 加入 780 个 LLM 生成的功能相近 distractor，总 79,141。
- 指标包括 Hit@1、MRR@10、Recall@K 和 FC@10；多技能任务中 Hit@1 表示任一 gold skill 排在第 1，FC@10 要求所有 gold skills 都进 top10。
- Body removal 实验比较 name+description 与 full text，并用 cross-encoder attention 诊断排除“只是文本更长”的解释。
- SkillRouter pipeline：bi-encoder 离线嵌入 full skill inventory，在线取 top-20；cross-encoder 使用完整 skill body 进行 rerank。
- 训练数据用 GPT-4o-mini 根据 skill metadata/body 合成真实任务 query；retriever 用 full skill text 做 InfoNCE。
- Hard negative mining 包含 lexical、embedding 和 LLM negatives；false-negative filter 通过 name dedup、body trigram Jaccard > 0.6、语义过滤去掉近重复假负例。
- Reranker 用 listwise cross-entropy 在 top-20 列表内排序，而不是 pointwise binary classification。

## 实验与发现
- 去掉 body 会造成大幅坍塌：BM25 Avg Hit@1 从 31.4% 到 0.0%；Qwen3-Emb-8B 从 64.0% 到 25.3%；Qwen3-Emb-8B x Qwen3-Rank-8B 从 68.0% 到 24.0%。
- 注意力分析显示 body 占 96.5% token，但中间层 name 字段虽只占 3.0% token 却达 26.3% attention，最终层回到 98.1% body attention；final body attention 与 body 长度相关系数 r=0.04，说明 body 不是单纯靠长度取胜。
- Encoder-only 中，SR-Emb-0.6B 平均 Hit@1 65.4，超过 8B base Qwen3-Emb-8B 的 64.0；SR-Emb-8B 达 68.0。
- Retrieve-and-rerank 中，SR-Emb-0.6B x SR-Rank-0.6B 平均 Hit@1 74.0，超过 16B Qwen3-Emb-8B x Qwen3-Rank-8B 的 68.0；8B scaling variant 达 76.0。
- Ablation 显示 false-negative filtering 将 encoder Hit@1 从 61.3 提到 65.3；reranker 的 pointwise BCE 只有 43.3 Hit@1，而 listwise CE 达 74.0。
- Supplementary benchmark SkillBench-Supp（256 queries，77K pool）上，1.2B SkillRouter Hit@1 0.641，略高于 16B Qwen base pipeline 的 0.637；8B SR pipeline 达 0.730。
- 端到端 agent 评估中，无技能 overall success 14.89%，oracle gold skills 32.67%；base router top-1 为 25.78%，SkillRouter top-1 为 27.56；top-10 为 25.45 vs 27.78。
- 服务效率：1.2B pipeline p50 495.8ms，16B Qwen pipeline p50 2900.1ms，约 5.8 倍更快且 GPU memory 低 15.8%。

## 局限/适用边界
结论针对大规模、高重叠 skill registry；小型目录中 metadata-only 可能足够。benchmark 来源有限，Hard distractor 是压力测试而非自然分布估计。端到端评估只覆盖四个 coding agents 和单一执行预算。Hit@1、R@10、FC@10 与 top-10 agent success 衡量的不是同一件事，不能互相替代。

## 对 Agent Harness Engineering 的启发
技能路由器应能读取 full skill body，即使下游 agent 只看到摘要；否则会在重叠技能池中误选。大规模 harness 要把 routing accuracy、shortlist coverage、full coverage 和端到端 success 分开报告。训练路由器时必须处理 near-duplicate false negatives，并优先用 listwise reranking 解决候选间细粒度排序。Skill body、测试样例和实现细节应成为可检索资产，而不是只保存在执行时才加载。
