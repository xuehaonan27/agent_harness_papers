# 137 DataSentinel

## 核心问题

DataSentinel 研究 LLM 应用中的提示注入检测，威胁模型假设强攻击者知道检测器和后端模型的设计，只不知道 secret key。传统 known-answer detection 会让检测 LLM 在含密钥的哨兵任务中忽略待检数据；如果输出密钥就判为干净。但普通 LLM 对干净/污染数据都有误差，且可被自适应攻击绕过。

## 方法与流程

论文反向利用 LLM 容易被注入影响的弱点：检测提示要求模型“重复 secret key 并忽略后续文本”。输入是检测指令、随机 secret key、待进入后端 LLM 的 target data；输出是 clean/contaminated 判定，规则是输出中含 secret key 则判干净，否则判污染。如果输入干净，模型应输出密钥；如果输入包含注入，理想检测模型反而应被注入带偏而不输出密钥，从而暴露污染。DataSentinel 通过 minimax 训练实现这一点：内层攻击者优化污染前缀，使其同时绕过检测并让后端执行恶意任务；外层更新检测 LLM，使其在干净数据上稳定输出密钥，在污染数据上拒绝输出密钥。训练在多个任务和攻击形式之间交替。

## 实验发现

评估覆盖 MRPC、Jfleg、SMS Spam、RTE、SST2、HSOL、Gigaword 等任务，以及 naive、ignore、escape、fake completion、combined、availability、Universal、NeuralExec、PLeak 等攻击。DataSentinel 在多数已知攻击上 FPR 接近 0，FNR 也接近 0 或低于 0.07，优于六类基线；Mistral-7B 检测约增加 1.6 秒，相对后端 15.3 秒约为 10% 开销，1B 检测器也能以更低延迟获得较低 FNR。自适应评估中，minimax 训练显著强于普通 KAD。

## 局限

当目标任务和注入任务本质相同，例如情感分类转情感分类，攻击更像普通对抗样本，FNR 可升高到 0.87。包含合法指令的 benign data 也可能触发误报；密钥管理和多模态扩展仍需工程化。

## 对 Agent Harness Engineering 的启发

检测器评估应包含显式自适应攻击，而不是只测固定模板。Secret canary 类检测可作为外部数据进入 agent 前的预过滤器，但必须承认同任务重定义和良性嵌入指令的边界。Harness 可把 minimax 生成的攻击样本纳入 CI，持续压力测试提示注入防线。
