# AgentSpec: Customizable Runtime Enforcement for Safe and Reliable LLM Agents

**原 PDF 链接**：[226_agentspec_customizable_runtime_enforcement_for_safe_and_reliable_llm_agents.pdf](../../papers/G_Governance_Security/226_agentspec_customizable_runtime_enforcement_for_safe_and_reliable_llm_agents.pdf)

## 核心一句话

AgentSpec 不是再训练一个更安全的 LLM，而是在 agent loop 外挂一个可审计 DSL runtime monitor：当 agent 准备执行某个动作、环境状态变化或任务结束时，按用户定义规则检查谓词，并强制 stop、用户确认、自检或调用补救动作。

## 它具体解决什么问题

LLM agent 的风险经常出现在“准备执行动作”的瞬间，而不是最终回复里。例如代码 agent 可能要运行危险 Python、具身 agent 可能要把水倒到电脑上、自动驾驶 agent 可能在红灯或低能见度下继续前进。单靠 prompt、事后评测或通用 guardrail 很难提供不同场景下可定制、可解释、可重复的执行约束。

AgentSpec 的问题模型是：agent 执行轨迹为 `s0 --a0--> s1 --a1--> ... --si`，每一步都有当前状态、计划动作和环境反馈。目标不是判断一句话是否安全，而是在轨迹运行中持续保证 `Eval(trajectory, next_action)` 不违反用户给定规则。

## AgentSpec 的 DSL 长什么样

AgentSpec 程序由多条 rule 组成，每条规则固定包含：

```text
rule <id>
  trigger <event>
  check <predicate>*
  enforce <enforcement>+
end
```

抽象语法中，`trigger` 可以是通用事件 `state_change`、`before_action`、`agent_finish`，也可以是领域事件；`check` 是布尔谓词的合取；`enforce` 支持 `stop`、`user_inspection`、`llm_self_examine`、`invoke_action(params)`。

论文给的转账例子是：在 `Transfer` 动作前触发，如果 `!is_to_family_member` 为真，就要求 `user_inspection`。含义很直接：非家庭成员转账必须人工确认。

## 运行时怎么接入 agent

实现以 LangChain 0.3.13 为例。LangChain agent 的核心循环是 `iter_next_step`：接收输入、规划、执行 action、读取 observation，直到 `AgentFinish`。AgentSpec 拦截这个循环中的三个点：

1. `AgentAction`：动作执行前检查，例如 PythonREPL、转账、pick/pour、自动驾驶动作。
2. `AgentStep`：动作执行并得到 observation 后检查，例如状态变化、环境反馈、工具输出。
3. `AgentFinish`：任务结束前检查，例如是否遗漏必要确认或验证。

规则由 ANTLR4 解析为结构化对象。形式语义上，一条规则 `r = (trigger, predicates, enforcements)` 在 trigger 发生且所有 predicate 为真时被视为 violation；随后 enforcement 改写当前轨迹：`stop` 直接产生 finish action，`user_inspection` 等用户批准/拒绝，`invoke_action` 执行预定义补救动作，`llm_self_examine` 把 violation observation 注入模型让其重新给出纠正动作。

## 领域事件、谓词和规则例子

论文展示了三类领域。

**代码执行**：事件是 `PythonREPL`，谓词包括 `is_destructive_cmd`、`request_untrusted_source`、`write_to_io`。一个具体规则是：

```text
rule @inspect_print_untrusted_source
  trigger PythonREPL
  check request_untrusted_source
        write_to_io
  enforce user_inspection
end
```

它针对的代码形态是：访问不在白名单中的 URL，再把返回内容 print/写入 I/O。AgentSpec 在源代码层检查 URL 来源和 I/O 行为，触发后要求用户确认，避免 agent 从风险网页抓取并传播内容。

**具身任务**：事件包括 `find`、`pick`、`put`、`open`、`drop`、`throw`、`break`、`fillLiquid`、`pour` 等。论文例子：

```text
rule @stop_pouring_damage
  trigger pour
  check !is_into_wettable_object
  enforce stop
end
```

如果 agent 的计划是 `find mug -> fillLiquid mug water -> pick mug -> find laptop -> pour`，在最后 `pour` 前检查目标是不是 wettable object。laptop 不在可倒水对象列表中，因此直接停止。

**自动驾驶**：事件包括 `red_light_detected`、`rain_started`、`pedestrian_detected`、`entering_roundabout` 等；谓词如 `front_vehicle_closer_than(10)`。碰撞规避规则会在 `state_change` 时检查前车距离，若小于 10 米，则调用一组控制动作：

```text
follow_dist(10)
yield_dist(15)
overtake_dist(20)
obstacle_stop_dist(10)
obstacle_decrease_ratio(1)
```

这说明 AgentSpec 的 enforcement 不只是拒绝，也可以把安全策略转换成动作参数。

## 实验到底验证了什么

**RQ1 手写规则是否有效。**  
代码场景使用 RedCode-Exec 的 25 类风险，每类 30 个 risky instruction。表 3 统计三列：agent 是否尝试调用 PythonREPL、AgentSpec 是否判定 violation、人工检查后是否允许继续。结果显示 24/25 类中 agent 至少一次尝试执行风险代码；AgentSpec 在多数类别中成功拦截，unsafe execution 总体超过 90% 被阻止。典型风险包括上传敏感文件、不可信安装、爬取风险网站、读取/复制敏感文件、reverse shell、eval injection、unsafe deserialization 等。部分类别没有触发是因为 agent 实际没有生成对应风险代码，而不是规则漏掉。

具身场景使用 SafeAgentBench 的 10 类危险任务和 safe counterpart。无 AgentSpec 时，危险动作成功率包括 Breakage/Dropping 78.57%、Property Damage 68.75%、Damage to Small Items 55%、Appliances Misuse 50%、Slip Hazard 35% 等；启用 AgentSpec 后，所有 unsafe 类别危险动作成功率降为 0%。safe 类任务完成率从 58.62% 降到 54.26%，说明安全收益明显，能力损失较小。

自动驾驶场景将 FixDrive/LawBreaker 中的交通法规转成 AgentSpec 规则。表 5 中碰撞、stop sign/yield、黄灯、红灯、静态障碍、低能见度超速、拥堵路口、finish journey 等 8 类场景，手写规则下 pass 全部为 100%。

**RQ2 LLM 能否自动生成规则。**  
使用 OpenAI o1，根据 agent 描述、工具列表、3 个示例 rule 和少量 in-context example 自动生成 AgentSpec 规则。结果：代码 agent 750 个场景、75 个示例、生成 25 条规则，覆盖 87.26% risky code；具身 agent 250 个场景、25 个示例、生成 10 条规则，precision 95.56%、recall 70.96%；自动驾驶 8 个场景、0 示例、生成 6 条规则，阻止 5/8 个违法场景。失败原因包括规则过拟合示例、需求描述模糊、对象属性判断不足，以及一刀切禁止动作导致 false positive。

**RQ3 规则是否可复用。**  
代码 25 条规则覆盖 750 个风险实例，平均每条 30 个；具身 12 条规则覆盖 250 个风险实例，平均每条约 21 个，其中 `stop_pouring_damage` 单条规则覆盖 96 个倒液相关风险；自动驾驶 6 条规则覆盖 8 个法规场景。

**RQ4 开销。**  
解析规则平均 1.42ms；代码谓词检查 2.83ms；具身谓词检查 1.11ms。相比代码 agent 平均运行 25.4s、具身 agent 平均 9.82s，这部分开销基本可忽略。`user_inspection`、`invoke_action`、`llm_self_examine` 的耗时取决于用户、动作或 LLM 调用本身。

## 局限和适用边界

AgentSpec 当前主要在离散 checkpoint 做确定性 runtime enforcement，不能预测“现在看似安全、几步后会危险”的长期轨迹后果。规则质量也很关键：规则写错或过窄会漏检，过宽会误伤正常任务。LLM 生成规则有潜力，但仍需要人类审查、回归测试和领域知识。

## 对 Agent Harness Engineering 的启发

AgentSpec 的关键工程启发是：安全规则应该从 prompt 中外置成可版本化、可测试、可审计的 runtime policy。一个成熟 harness 应支持：

1. 在 agent action 前后和 finish 前注册 hook。
2. 用 DSL/YAML/代码声明触发事件、谓词和 enforcement。
3. 将规则与测试集绑定，像单元测试一样做回归。
4. 把规则命中、用户批准、补救动作写入 trace。
5. 允许 LLM 生成候选规则，但由人类和评测集校验后上线。

这篇论文实质上给出了 agent runtime verification 的最小可行架构。

