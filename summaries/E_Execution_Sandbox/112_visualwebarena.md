# VisualWebArena: Evaluating Multimodal Agents on Realistic Visually Grounded Web Tasks

**原 PDF 链接**：[papers/E_Execution_Sandbox/112_visualwebarena_evaluating_multimodal_agents_on_realistic_visual_web_tasks.pdf](../../papers/E_Execution_Sandbox/112_visualwebarena_evaluating_multimodal_agents_on_realistic_visual_web_tasks.pdf)

## 核心一句话

VisualWebArena 在自托管真实网站上构造 910 个视觉落地网页任务，证明多模态 web agent 虽优于纯文本 agent，但距离人类成功率仍有巨大差距。

## 解决的问题

多数 web agent benchmark 依赖文本/HTML/AXTree，忽略现代网页中颜色、图片、布局、图标、商品照片、帖子图片等视觉信息。纯文本 agent 很难处理“买一件绿色 polo”“找到这张图片对应帖子”“按图片里的地址配送”等自然任务。需要一个既可复现又能考察视觉理解、网页导航和状态修改的 benchmark。

## 核心思想

继承 WebArena 的自托管、确定性、执行式评测框架，新增 Classifieds 网站并复用 Shopping、Reddit，所有任务都要求视觉理解。用 screenshot、caption、accessibility tree 和 Set-of-Marks 元素标注来评测不同 LLM/VLM agent 表现。

## 方法/系统/算法精华

环境形式化为 POMDP，观察包括 URL、tabs、当前页面内容、截图，以及 25.2% 任务中的输入图片。网页内容可表示为 DOM、AXTree、原始截图或 SoM 截图；SoM 给每个可交互元素画框并编号，使 VLM 可用 ID 选择动作，避免输出精细坐标。动作空间包含 click、type、press、scroll、tab 操作、URL 导航和 `stop [answer]`，多数动作以当前观察中的元素 ID 为参数。状态由自托管网站的页面、数据库和用户操作结果维护；导航/操作任务的 evaluator 会用 locator 从最终页面或数据库里取图像/文本，再用视觉或文本函数判定。评测除 exact_match、must_include、fuzzy_match 外，还引入 must_exclude、eval_vqa 和 eval_fuzzy_image_match，可检查开放式视觉结果、图片相似度和网页最终状态。

## 实验与发现

VisualWebArena 包含 910 个任务、314 个模板，分布在 Classifieds、Shopping、Reddit；Classifieds 是新增站点，含 65,955 条带商品图的列表，Shopping/Reddit 继承 WebArena 的自托管栈；46 个任务不可完成，要求 agent 说明原因。任务还标注 action difficulty 和 visual difficulty：动作难度按人工预计步数分 3 步以内、4-9 步、10 步以上，视觉难度按颜色/形状、OCR/细粒度属性、多图匹配等区分。人类在 230 个代表任务上成功率 88.7%。模型方面，纯文本 GPT-4 仅 7.25%，给 GPT-4 加 BLIP-2 caption 后提升到 12.75%；GPT-4V 多模态达到 15.05%，GPT-4V + SoM 达 16.37%。SoM 在视觉密集的 Reddit/Classifieds 上提升更明显。GPT-4V+SoM 在 OCR 任务上表现较差（13.4% vs 非 OCR 16.9%），精确图片匹配并非主要瓶颈（18.9%），带输入图片任务反而略高（19.0%）。

## 局限/适用边界

最强模型成功率仍远低于人类，说明视觉理解、规划、导航和错误恢复都不足。VQA/LLM fuzzy evaluator 本身可能带来噪声。任务虽然视觉化，但仍在三个网站域内；真实开放 web 的动态性、登录、反机器人和安全风险未完全覆盖。SoM 对 GPT-4V 有用，但对较弱 VLM 不稳定。

## 对 Agent Harness Engineering 的启发

浏览器 harness 不应把截图当附加信息，而应把视觉 grounding 纳入任务定义、动作选择和评测函数。SoM/元素 ID 是比坐标更稳定的多模态动作接口。评测器需要能验证最终状态、文本答案、图片相似和 VQA 条件。对生产级 agent，OCR、密集视觉布局、跨图像检索和不可行任务判断应成为常规回归集。
