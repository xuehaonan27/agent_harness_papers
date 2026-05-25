# OSWorld: Benchmarking Multimodal Agents for Open-Ended Tasks in Real Computer Environments

- 原 PDF 链接：`papers/E_Execution_Sandbox/234_osworld_benchmarking_multimodal_agents_for_open_ended_tasks_in_real_computer_environments.pdf`
- 核心一句话：OSWorld 用真实虚拟机、真实桌面应用、鼠标键盘动作和按任务定制的执行式评测，揭示当前多模态 agent 距离通用电脑助手仍有巨大差距。

## 解决的问题

现有数字 agent 基准常是静态演示、单一网站/应用、简化动作空间，或只比较 action 序列，不能反映真实电脑使用中的多应用工作流、GUI/CLI 混合、窗口噪声和多种正确路径。训练和评估通用桌面 agent 需要一个可复现、可初始化、可交互、可执行验证的真实计算机环境。

## 核心思想

OSWorld 把真实操作系统放进虚拟机，通过配置文件恢复任务初态、让 agent 用截图/a11y tree 观察、用 pyautogui 鼠标键盘代码行动，完成后从 VM 抽取文件、配置、界面树等状态并运行任务专属 evaluator。虚拟机既提供真实应用复杂度，也保护宿主机并支持 snapshot reset。

## 方法/系统/算法精华

环境包含 Coordinator、Task Manager、Simulator、VM controller。任务配置定义 VM snapshot、下载文件、打开应用、调整窗口、准备账号/配置等 setup；评测配置定义 postprocess、getter、expected artifact 和 evaluator function。输入是自然语言任务、当前 VM observation 和历史动作；输出是 pyautogui Python 代码、`WAIT`、`FAIL` 或 `DONE`。Simulator 在 VM 内执行鼠标键盘代码，Task Manager 在结束后把文件、配置、截图、a11y tree 或云端状态取回宿主机，交给 evaluator 判定。观察空间包括全屏截图、accessibility tree、终端输出等；动作空间覆盖 move/click/type/hotkey/drag/scroll，以及 WAIT、FAIL、DONE。主 benchmark 在 Ubuntu 上包含 369 个任务，覆盖 Chrome、VLC、Thunderbird、VS Code、LibreOffice、GIMP、文件管理器和终端等，并有 43 个 Windows 分析任务。数据集含 302 个初态、134 个执行式评价函数、30 个不可行任务。

## 实验与发现

人类平均成功率 72.36%，WebArena 对照为 88%，说明任务更复杂；人类中位完成时间 111.94 秒。当前模型表现很低：最佳 GPT-4 基于 a11y tree 为 12.24%，GPT-4V 截图+a11y 约 12.17%，纯截图+pyautogui 只有约 5%-6%，workflow 多应用任务最高仅 6.57%。模型在 OS/CLI 类任务上相对较好，在 Office GUI、复杂多应用流程上很差。高分辨率截图通常提升表现，保留最近 3 轮 observation/action 的文本历史有帮助，但图像历史帮助有限；SoM 标注可降低坐标负担，但在专业软件里会因标注质量和对象选择失误带来新错误。常见错误包括坐标点击不准、重复动作、无法处理弹窗/窗口扰动、缺乏专业软件操作知识。

## 局限/适用边界

主集集中在 Ubuntu 和开源应用，Windows 任务因版权与激活限制较少。执行评测主要关注任务完成结果，对 agent 无关破坏性副作用检测不足。a11y tree 质量依赖应用实现；真实开放环境安全风险尚未充分量化。任务构建人工成本高，仍可能有 false positive/negative。

## 对 Agent Harness Engineering 的启发

桌面 agent harness 必须把“真实状态初始化”和“最终状态验证”作为一等公民，不能只录制轨迹。VM snapshot、任务级 setup/postprocess/getter/evaluator、视频/日志记录、窗口噪声测试、不可行任务都应内建。对安全评测，还需要新增副作用检测：agent 是否误删文件、泄露账号、打开危险页面或执行超出任务范围的系统操作。
