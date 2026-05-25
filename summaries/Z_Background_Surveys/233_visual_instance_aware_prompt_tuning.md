# Visual Instance-aware Prompt Tuning

**原 PDF 链接**：[233_visual_instance_aware_prompt_tuning.pdf](../../papers/Z_Background_Surveys/233_visual_instance_aware_prompt_tuning.pdf)

## 核心一句话

ViaPT 将视觉 prompt 从固定数据集级参数推进到输入实例级动态 prompt，并用 PCA 控制跨层信息流。

## 解决的问题

传统 VPT 对整个下游数据集学习一组静态 prompt，假设同一任务中所有图像都适合同一提示。这在细粒度分类、域偏移和类内差异大的数据上不充分，也容易偏向主导类别。

## 核心思想

每个输入图像都生成自己的 instance-aware prompt，同时保留 dataset-level prompt 以维持全局任务信息。随后把两类 prompt 拼接并用 PCA 保留最重要的提示维度，再用可学习参数补齐维度，在“继承上一层信息”和“允许本层适配”之间取平衡。

## 方法/系统/算法精华

ViaPT 的输入是图像 token 和数据集级 learnable prompts，输出是分类预测；训练时冻结视觉 backbone，只更新 prompt generator、dataset prompt 和 head。它使用轻量 2 层卷积 prompt generator 读取图像 token，输出高斯分布的均值和标准差，再通过重参数化采样生成 `lambda` 个 instance prompt；剩余 prompt token 保持为 dataset-level prompt。训练目标为交叉熵加 KL 正则，使实例 prompt 分布与标准高斯对齐，减小 instance prompt 与普通 prompt 的尺度差异。Balanced Prompt Propagation 将上一层 prompt features 做 PCA 降到 `m` 维，与 `d-m` 维可学习参数拼接后输入下一层。VPT-Deep 可视为 `m=0`，VPT-Shallow 可视为 `m=d`，ViaPT 取中间值以平衡“保留上一层提示信息”和“允许本层重新适配”。推理时为避免随机采样不稳定，可固定随机种子一次性采样，或多次采样取平均。

## 实验与发现

论文在 FGVC、HTA、VTAB-1k 共 34 个数据集上评估，并与 full fine-tuning、VPT、SA2VP、VFPT 等 PEFT 方法比较。ViT-Base/16 上 ViaPT 达到 FGVC 91.40%、HTA 92.20%、VTAB-1k 76.36%，超过 full fine-tuning 的 88.54%、85.80%、65.57。在 VTAB Structured 上达到 61.25%，说明 instance-aware prompt 对结构化/分布偏移任务尤其有帮助。Swin-Base 上也在 Natural 和 Structured 类别取得最佳结果。消融显示去掉 PCA 平均降到 74.35，去掉 instance prompt 降到 75.03，二者都去掉降到 73.18；这支持论文主张：动态实例提示和受控跨层信息流都不可替代。

## 局限/适用边界

方法引入随机采样，推理需多轮平均或固定采样来稳定输出；多轮平均会增加推理成本。PCA 维度 `m`、instance prompt 数量、KL 权重和生成器设计会影响性能。论文集中在视觉分类，向检测、分割或多模态 agent 场景迁移仍需验证；PCA 也只是线性压缩，未必能保留所有任务关键提示信息。

## 对 Agent Harness Engineering 的启发

ViaPT 的关键启发是：prompt 不必只按任务静态配置，也可以按输入实例动态生成。Agent harness 可借鉴这一点，为不同任务状态、用户上下文、风险级别和工具环境生成实例级 system hints，同时保留全局策略 prompt，并用压缩机制控制上下文膨胀。
