# 126 VeriSafe Agent

## 核心问题

VeriSafe Agent 面向移动 GUI agent 的动作安全。移动端任务常包含支付、发消息、预订、修改账号等不可逆操作，而 GUI agent 依赖视觉识别和概率规划，容易在状态理解或下一步选择上出错。论文认为，事后反思无法阻止已经发生的高风险动作，纯 LLM 预检查又会累积判断误差，因此需要确定性的动作前验证。

## 方法与流程

系统把用户自然语言指令自动形式化为 DSL 规则，并把 App 状态和动作语义暴露给逻辑验证器。输入是用户指令、当前 GUI 状态、候选点击/输入动作，以及开发者定义的状态谓词和触发器；输出是允许执行、阻断执行或带修正路线图的反馈。开发者用库定义 typed state variables、pre-action triggers 和 post-action update triggers；Intent Encoder 使用 GPT-4o 等大模型生成 Horn-clause 风格的目标谓词，并通过语法/类型检查、语义回译比较和经验驱动 predicate memory 自我修正。运行时，Verifier 对候选动作做两层判断：谓词级软反馈帮助 agent 纠偏，规则级硬阻断保护关键动作。Feedback generator 会给出未满足条件和下一步路线图。

## 实验发现

评估覆盖 18 个 App、300 条指令，并与 M3A GUI agent 集成。VeriSafe Agent 的意图形式化准确率约 94.33%-98.33%，FPR 1.3%、FNR 0.3%，相比反思式验证提升 16.33-30 个百分点。加入 VSA 后，任务完成率提升 90%-130%；在失败恢复中，warm predicate memory 能修正 13/15 个失败任务，cold 版本修正 9/15，而反思基线没有修正成功。开发者负担约为每个 App 58.77 个 predicate、437 行代码。

## 局限

方案依赖 App 开发者提供状态和触发器，闭源 App 只能近似模拟；大模型自动形式化可能遗漏约束；predicate memory 需要积累；极高风险动作仍应有人确认。

## 对 Agent Harness Engineering 的启发

UI agent 的 harness 应在动作执行前验证“该动作是否满足用户目标和当前状态约束”，而不是只审核屏幕文本或最终回复。App 级语义状态、关键动作门禁和可解释失败反馈值得成为标准接口。对不可逆操作，应把逻辑验证、权限确认和审计日志绑定在同一执行路径上。
