# SkillRet: A Large-Scale Benchmark for Skill Retrieval in LLM Agents

- 原 PDF 链接：[https://arxiv.org/pdf/2605.05726](https://arxiv.org/pdf/2605.05726)

## 核心一句话

SkillRet 把“从大规模长文档技能库中检索一个或多个可复用技能”单独建成基准，证明通用检索模型和通用 reranker 不足以可靠支撑 LLM Agent 的技能路由。

## 解决的问题/问题模型

LLM Agent 的能力越来越依赖外部技能库，但技能文档往往很长，包含安装、触发条件、过程约束和示例，不能像短工具描述一样全塞进上下文。真实任务还可能需要多个技能协同，用户也不会明确说出技能名。论文将问题定义为：给定一个自然语言任务查询，在数千到上万个技能文档中检索所有相关技能，并用排序质量、召回和多技能完整性衡量。

## 核心思想

把技能检索视为独立基础设施，而不是普通文档检索的附属任务。SkillRet 从公开 Claude skill/plugin 生态构造长文档技能库、合成并人工验证多技能查询，再训练专门的 embedding 与 reranker，用来评估“技能文档级”的语义匹配能力。

## 方法/系统/算法精华

数据来自 `claude-plugins.dev` 的 22,795 个公开技能，经过描述恢复、语言筛选、许可检查、内容去重、名称与描述去重后得到 17,810 个技能。论文进一步用结构化语义标签构造 6 个大类、18 个子类的技能分类体系，并通过人工验证确认主类与子类标注质量。

查询构造采用“先采样技能、再反向生成任务”的方式：给定 1 到 3 个目标技能及 GAIA 风格种子，让生成器写出不显式提及技能名、但必须依赖这些技能才能完成的用户请求。训练查询由 Qwen3.5-122B-A10B 生成，评测查询由 Claude Opus 4.6 生成，以降低同一生成器风格被检索模型利用的风险；随后用 n-gram 泄漏过滤、三视角 LLM 审查（技能一致性、请求质量、区分度）和人工专家校验控制可解性、区分度和标注质量。训练集包含 10,123 个技能和 63,259 个查询；评测集包含 6,660 个技能和 4,997 个查询，且训练/评测技能不重叠。

每个技能以 `name | description | skill_md` 表示，文档中位数约 1,583 tokens，平均约 2,083 tokens，95 分位约 5,531 tokens，最大超过 47k tokens。模型输入是自然语言 query 和候选技能文档库，输出是按相关性排序的技能列表；单技能任务要求目标技能排前，多技能任务要求所有目标技能都被召回。评测指标包括 NDCG@k、Recall@k 和 Completeness@k，其中 Completeness 衡量多技能任务是否找全所有必需技能，即该 query 的 Recall@k 是否为 1。

论文还提供训练用的 retrieval 数据：从训练 split 构造 127,190 个正向 query-skill 对，用 MultipleNegativesRankingLoss 和 batch 内负例微调 Qwen3-Embedding-0.6B/8B；reranker 则在专用 pairwise/binary 打分数据上训练，并接在 SkillRet-Embedding-0.6B 的候选之后重排。

## 实验与发现

BM25 在 NDCG@10 上约 48.86，强 encoder-only 模型 bge-large-en-v1.5 约 55.82，未微调 Qwen3-Embedding-8B 约 66.55；专门训练的 SkillRet-Embedding-0.6B 达到约 78.03，8B 版本达到约 83.45。领域专用 SkillRet-Reranker-0.6B 继续提升效果，但通用 reranker 有时反而伤害排序，说明技能检索不是普通语义相似度任务。

论文还发现，MTEB 检索分数与 SkillRet 表现只有中等相关，很多通用强模型在技能路由上并不稳定。句子擦除实验显示，专用模型更依赖技能文档中少数任务相关句子，而不是被冗长背景稀释。类别上，信息检索和 AI Agent 相关技能更难，数据与机器学习类相对容易。

## 局限/适用边界

查询主要由 LLM 合成并经人工筛选，仍不等同于真实生产流量。论文评估的是检索质量，不覆盖技能执行、权限、安全、副作用和跨技能编排成功率。技能来源偏向 Claude skill/plugin 生态，未必代表所有企业内部工具库。

## 对 Agent Harness Engineering 的启发

Agent Harness 不应把大量技能直接暴露给模型，而应有专门的技能检索层，支持长文档索引、多技能召回和 rerank。评测时除了 Recall/NDCG，还要记录多技能 Completeness，否则容易漏掉组合任务中的关键能力。技能 taxonomy 可用于路由诊断：不是只看总分，而是定位哪些能力域检索失败。
