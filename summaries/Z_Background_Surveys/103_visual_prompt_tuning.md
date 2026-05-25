# Visual Prompt Tuning

**原 PDF 链接**：[103_visual_prompt_tuning.pdf](../../papers/Z_Background_Surveys/103_visual_prompt_tuning.pdf)

## 核心一句话

VPT 将 prompt tuning 从 NLP 推广到视觉 Transformer：冻结大模型，只训练少量视觉 prompt token 和任务头，即可高效适配下游任务。

## 解决的问题

大规模视觉 backbone 在多任务部署时，全量 fine-tuning 需要为每个任务保存一份完整模型，存储和训练成本高。只调线性头、bias、adapter 等方法虽然省参数，但常低于 full fine-tuning。

## 核心思想

与其修改 backbone，不如修改输入序列。VPT 在 ViT 的 patch token 前插入可学习 prompt token，训练时冻结 Transformer，仅更新 prompt 和分类头。论文提出 VPT-shallow 和 VPT-deep：前者只在第一层插入 prompt，后者在每层输入处插入层级 prompt。

## 方法/系统/算法精华

VPT 的输入是图像 patch embedding 和一组任务级可学习 prompt token，输出是下游分类预测；训练时只更新 prompt token 和分类 head。ViT 原本处理 `[CLS] + patch embeddings`，VPT 扩展为 `[CLS] + prompt embeddings + patch embeddings`。VPT-shallow 只在第一层插入 `p` 个 `d` 维 prompt，随后这些 prompt 随 Transformer 层传播；VPT-deep 为每层输入提供独立 prompt，上一层输出的 prompt 不再传入下一层。以 ViT-B/16、`d=768`、50 个 prompt 为例，shallow 只增加约 0.038M 参数，deep 增加约 0.46M 参数，分别约为 backbone 的 0.04% 和 0.53%。它本质上是输入空间的低参数任务适配器，不改动 attention、FFN 和预训练权重。

## 实验与发现

论文在 FGVC 5 个任务和 VTAB-1k 19 个任务上比较 full、linear、partial、MLP、sidetune、bias、adapter 等方法，报告 FGVC 平均准确率和 VTAB Natural/Specialized/Structured 分组准确率。ViT-B/16 上 VPT-deep 在 24 个任务中 20 个超过 full fine-tuning，总参数约 1.18 倍，而 full 为 24.02 倍；VPT-deep 在 FGVC、VTAB Natural/Specialized/Structured 上分别为 89.11、78.48、82.43、54.98。数据量消融显示 VPT-deep 在低数据规模下比 full/linear/adapter 更稳定；规模实验覆盖 ViT-B/L/H，Swin-B 实验表明 VPT 也适用于层级 Transformer，但在 Swin 上 full fine-tuning 仍有最高准确率。

## 局限/适用边界

VPT 针对视觉识别任务和 Transformer backbone 效果最明确；对非 Transformer、检测/分割等密集预测、强分布外泛化仍需要额外验证。Prompt 数量、插入层数、学习率和初始化会影响结果，deep prompt 参数虽少但仍需要任务级调参。它也没有解释 prompt token 学到的视觉语义，只证明了这种参数化适配有效。

## 对 Agent Harness Engineering 的启发

这篇论文为“冻结大模型、外挂小型可学习控制面”提供了经典范式。Agent harness 中的工具选择器、策略头、领域路由器也可借鉴这种思想：尽量冻结基础模型，把任务适配集中在可审计、可版本化、低成本的外部参数或 prompt 层。
