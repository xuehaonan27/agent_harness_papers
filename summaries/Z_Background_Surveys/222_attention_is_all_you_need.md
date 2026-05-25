# Attention Is All You Need

**原 PDF 链接**：[222_attention_is_all_you_need.pdf](../../papers/Z_Background_Surveys/222_attention_is_all_you_need.pdf)

## 核心一句话

Transformer 用纯 attention 取代 RNN/CNN 序列建模，奠定了现代 LLM 与 agent backbone 的基础架构。

## 解决的问题

RNN 按时间步顺序计算，训练难以并行，长距离依赖路径长；CNN 虽可并行，但远距离位置交互需要多层堆叠。机器翻译等序列转导任务需要同时获得全局依赖建模、并行训练和高质量生成。

## 核心思想

用 self-attention 让序列中任意两个位置在一层内直接交互，并通过 multi-head attention 让不同头关注不同表示子空间和位置关系。模型完全抛弃 recurrence 和 convolution，仍保留 encoder-decoder 结构。

## 方法/系统/算法精华

Transformer 的输入是 token embedding 加 positional encoding，encoder 输出上下文化表示，decoder 自回归输出下一个 token 分布。Scaled Dot-Product Attention 计算 `softmax(QK^T / sqrt(d_k))V`，缩放因子避免高维点积进入 softmax 饱和区。Multi-head attention 将 Q/K/V 投影到多个头并行计算，再拼接投影；论文 base 配置使用 6 层 encoder、6 层 decoder、8 个 attention heads、残差连接和 layer normalization。Encoder 每层由 multi-head self-attention 和 position-wise FFN 组成，Decoder 增加 encoder-decoder attention，并用 mask 将未来位置设为 `-inf` 以保持自回归。位置编码用 sinusoidal 或 learned embedding，为无递归模型提供顺序信息。相比 RNN，self-attention 的最大路径长度为 O(1)，但每层复杂度为 O(n^2 d)。

## 实验与发现

Transformer big 在 WMT 2014 英德翻译达到 28.4 BLEU，超过此前最佳结果 2 BLEU 以上，训练用 8 块 P100 约 3.5 天；英法达到 41.0 BLEU，并以少于此前 SOTA 约四分之一训练成本完成。消融表明单头 attention 比最佳设置低约 0.9 BLEU，过多头也会下降；减小 attention key size 会伤害质量；增大模型、dropout、label smoothing 和 checkpoint averaging 对 BLEU 有明显收益；学习式位置编码与 sinusoidal 表现接近。

## 局限/适用边界

标准 self-attention 对序列长度是二次复杂度，长上下文成本高，论文也提到未来可研究 local/restricted attention 处理大输入输出。论文主要在机器翻译上验证，后来扩展到语言、视觉和多模态需要额外工程与训练规模。Attention 分布有解释性线索，但不等于完整因果解释；encoder-decoder 翻译设置也不同于现代 decoder-only agent backbone。

## 对 Agent Harness Engineering 的启发

Agent harness 的很多问题，如长上下文、工具轨迹和多 agent 消息，都建立在 Transformer 的上下文建模能力上。但二次复杂度和位置建模限制意味着 harness 必须做上下文压缩、记忆检索、轨迹裁剪和 token 预算管理，不能简单把所有日志塞进模型。
