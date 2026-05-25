# Retrieval-Augmented Generation for Large Language Models: A Survey

## 原 PDF 链接

https://arxiv.org/pdf/2312.10997

## 核心一句话

RAG 评测应同时覆盖 retrieval quality、generation quality 和鲁棒能力，而不是把 RAG 当普通 QA 系统只报 EM/F1。

## 解决的问题/评测对象

论文系统综述 LLM 时代 RAG 的范式、组件和评测体系，评测对象包括检索、生成、增强流程以及面向 QA、IE、对话、代码搜索、事实核查等下游任务的 RAG 系统。

## 核心思想

RAG 从 Naive RAG 发展到 Advanced RAG 和 Modular RAG：早期是 indexing-retrieval-generation 线性流程，后续加入 query rewrite、reranking、context compression、iterative/recursive/adaptive retrieval、fine-tuning 等模块。评测也必须从“最终答案分数”扩展到检索和生成的分层诊断。

## 方法/指标/基准设计精华

- RAG 标准输入/输出：输入为用户查询和外部知识库；indexing 阶段将文档切块、编码并入库，retrieval 阶段根据 query 取回 chunk/doc，generation 阶段将 query+context 输入 LLM 并输出答案、引用或后续动作。
- 评测目标：retrieval quality 与 generation quality。前者看检索到的内容是否相关、完整、排序合理；后者看答案是否正确、忠实、相关、可引用。
- 传统任务指标：QA 用 EM/F1，事实核查用 accuracy，文本生成用 BLEU/ROUGE/ROUGE-L。
- 检索指标：Hit Rate、MRR、NDCG 等。
- 三个质量分数：context relevance、answer faithfulness、answer relevance。
- 四类能力：noise robustness、negative rejection、information integration、counterfactual robustness。
- 代表性 benchmark/tool：RGB、RECALL、CRUD 侧重 RAG 能力评测；RAGAS、ARES、TruLens 使用 LLM judge 给出质量分数。论文还按 26 个下游任务和近 50 个数据集梳理 RAG 应用，覆盖 QA、信息抽取、事实核查、对话、推荐、代码搜索等。

## 实验与发现

综述指出 RAG 评测尚未标准化，很多表格中的指标仍来自传统 NLP/IR，并不能成熟刻画 RAG 特有失效。Naive RAG 的固定 indexing-retrieval-generation 流程容易遇到低质量 chunk、查询不匹配和上下文冗余；Advanced RAG 用 pre-retrieval query rewrite/expansion、post-retrieval reranking/compression 处理；Modular RAG 进一步加入 routing、memory、task adapter、iterative/recursive/adaptive retrieval。长上下文不完全替代 RAG：一次塞入全部文档会降低速度，且不如检索式引用可观察。RAG 鲁棒性复杂，噪声或矛盾文档会显著影响输出；论文提到有研究发现加入无关文档反而可使准确率提升超过 30%，说明“相关性越高越好”的直觉并不总成立，检索与生成耦合需要专门评测。

## 局限/适用边界

论文是 survey，未提供统一实证复测。RAG 技术和工具迭代很快，表中 benchmark/metric 可能很快落后；许多指标只适合某类任务，难以跨领域横比。LLM judge 工具本身也有 prompt/model 依赖。

## 对 Agent Harness Engineering 的启发

构建 RAG agent benchmark 时应显式分离 retriever、reranker、context compressor、generator 的贡献，并加入噪声文档、缺答案拒答、多文档整合、反事实文档和来源追踪测试。生产 harness 还应报告 freshness、token/latency cost、引用可验证性和安全边界。
