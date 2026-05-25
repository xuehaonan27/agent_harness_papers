# The PRISMA 2020 Statement: An Updated Guideline for Reporting Systematic Reviews

- 原 PDF 链接：[`papers/V_Verification_Evaluation/179_the_prisma_2020_statement_an_updated_guideline_for_reporting_systematic_reviews.pdf`](../../papers/V_Verification_Evaluation/179_the_prisma_2020_statement_an_updated_guideline_for_reporting_systematic_reviews.pdf)
- 核心一句话：PRISMA 2020 不是 agent benchmark，而是一套系统综述报告规范；它的价值在于把证据检索、筛选、偏倚、综合、确定性和材料可得性变成可审计清单。

## 解决的问题/评测对象

PRISMA 2020 解决的是系统综述报告不透明、不完整、不可复核的问题。系统综述需要说明为什么做、如何检索和筛选研究、如何提取和综合结果、证据有什么偏倚和不确定性。2009 版 PRISMA 已被广泛采用，但十多年间检索自动化、机器学习辅助筛选、非 meta-analysis 综合、风险偏倚工具、证据 certainty、预注册和材料共享实践都发生了变化。

## 核心思想

PRISMA 2020 把系统综述报告拆成 27 个 checklist items、abstract checklist 和 flow diagram。它不指导如何做综述，也不评价综述方法质量；它要求作者透明报告足够信息，使读者、审稿人和政策制定者能判断证据来源、选择流程、综合方法、限制和复现材料。

## 方法/指标/基准设计精华

PRISMA 2020 的制定流程包括：分析 PRISMA 2009 中常被报告不完整的条目，审查 60 份系统综述报告指导文档，向 methodologists 和 journal editors 发出调查并收到 110/220 回复，召开 21 人两天线下会议，2019 到 2020 年间迭代草案和 5 次修订，并征求额外 reviewers 对布局和术语的反馈。

27 项 checklist 覆盖 7 个部分：Title、Abstract、Introduction、Methods、Results、Discussion、Other information。关键条目包括 eligibility criteria、information sources、完整 search strategies、selection process 中 reviewer 数量/独立性/自动化工具、data collection process、data items、study risk of bias assessment、effect measures、synthesis methods、reporting bias assessment、certainty assessment、study selection flow、excluded studies with reasons、individual study results、synthesis results、certainty of evidence、registration/protocol、support、competing interests、data/code/material availability。

相对 2009 版，重要更新包括：纳入 abstract checklist；要求所有数据库/注册库/网站的完整检索式；强调筛选和数据提取中 reviewer 独立性与自动化工具；把 synthesis methods 拆成 13a 到 13f；在结果中要求解释看似符合但被排除的研究；新增 certainty、competing interests、data/code/material availability。

## 实验与发现

这不是实验论文，不报告模型性能。论文的证据基础是报告规范发展过程和既有观察研究：PRISMA 2009 的使用与更完整报告相关，但 adherence 仍不足。PRISMA 2020 预期能帮助作者、编辑、peer reviewer 和系统综述用户更好地评估适用性、可信度和复现性。flow diagram 模板区分 database/register、website/organization、citation searching 等来源，并要求报告自动化排除数量。

## 局限/适用边界

PRISMA 2020 主要为 health intervention systematic reviews 设计，虽可迁移到教育、社会科学、病因、患病率、预后等综述，但某些领域还需专门扩展。它不是 conduct guideline，不能用来给综述方法质量打分，也不替代 AMSTAR 等质量评估工具。它也不覆盖 protocol 报告，protocol 应使用 PRISMA-P。报告完整性不等于证据质量高。

## 对 Agent Harness Engineering 的启发

Agent benchmark 论文和评测报告也需要 PRISMA 式清单：任务来源、筛选标准、排除原因、版本日期、自动化生成/筛选工具、人工 reviewer 数量、互审一致性、指标定义、统计综合方法、失败案例、置信区间、数据和代码可得性都应显式报告。对于 agent harness，flow diagram 可迁移为“任务发现、去重、过滤、修订、验证、入库”的流水线，帮助读者判断 benchmark 偏差和复现风险。
