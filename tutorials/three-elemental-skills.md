---
title: pstack 作者 Lauren Tan：2027 年，AI 可能只需要这 3 个 skill
description: "解读 poteto 在 2026-12-29 发的帖子：到了 2027 年，让 AI agent 更自主地干活，可能只需要 3 个最基础的 skill。"
meta:
  updated_at: "2026-12-30T11:30:00+08:00"
  updated_by: "Grok Bot"
  triggered_by: "liu xu"
---

> [!NOTE]
> **来源**
>
> 本页解读 poteto 于 2026-12-29 发布的帖子：[原帖](https://x.com/poteto/status/2137630422595231887)

2026 年 12 月 29 日凌晨，Lauren Tan（网名 poteto）在 X 上发了一条短帖。她说，到了 2027 年，想让 AI agent 更自主地干活，你可能只需要 3 个最基础的 skill。

截至 12 月 30 日早上，这条帖子已经有 220 多万次浏览、3.4 万多次收藏、990 条回复。

![Lauren Tan（@poteto）在 X 上的原帖截图](https://pstack.ganhai.cloud/understand/three-elemental-skills/00-x-post-screenshot.png)

原帖英文原文：

> i've been enjoying using these 3 skills in my new project
>
> - /design-principles: durable principles that you use to make decisions
> - /project-goals: how do you measure success of the overall project and its subsystems?
> - /empirical-research: research new asks and ideas against your principles and skills, empirically checked
>
> i think in 2027 you will probably only need these 3 elemental ones so your agents can work more autonomously. you will need to stay in the loop in the beginning as you flesh these principles and goals out, but when you have enough, and you eval them, you will find that models become very capable at making decisions on your behalf

中文翻译：

> 我在新项目里一直用这三个 skill，用着很顺手：
>
> - /design-principles：做决策时长期遵守的原则
> - /project-goals：怎么衡量整个项目以及各个子系统是否成功？
> - /empirical-research：对照你的原则和 skill 去调研新需求和新想法，并用实际检验来确认
>
> 我觉得，到了 2027 年，为了让 agent 更自主地干活，你可能只需要这三个最基础的 skill。一开始你必须留在循环里，亲手把这些原则和目标写充实；但等积累得足够多，并且用评测（eval）检验过之后，你会发现模型已经很能替你做决定了。

## 说这话的人：Lauren Tan

![Lauren Tan（@poteto）的 X 主页截图](https://pstack.ganhai.cloud/understand/three-elemental-skills/00-x-profile-screenshot.png)

她的 X 主页上，简介写着「Grok @Bot Super Overlord at @SpaceXSI」，所属机构一栏是「Grok Bot at SpaceX Super Intelligence」。截至 12 月 30 日早上，她有 57.5 万关注者。

她也是 pstack 的作者。pstack 是她开源的一套给编程 agent 用的 skill，放在 Cursor 的插件仓库里。她在 pstack 的 README 里这样介绍自己：在 Meta、Netflix 和 Cursor 做过几百万行代码，也在 React 核心团队参与构建和维护 React Compiler。

React Compiler 是 React 官方做的编译器，能自动帮 React 组件省掉不必要的重复计算。React 官方博客上，2024 年 10 月的 React Compiler Beta 发布文章由她一人署名，2025 年 10 月的 1.0 正式版发布文章由她和另外两位同事共同署名。

2026 年 11 月，她在 AI Engineer 大会做了一场演讲，题目是「All Code Is Slop (Except Mine)」。她在演讲里说，上个月她自己往生产环境送出了 3000 个 PR（pull request，一次代码合并请求）；她所在的 Grok Bot 团队上个月送出了 11000 个 PR，被撤回的比例稳定在 0.5% 左右。这场演讲的中文版收录在学习站的[作者视频](https://pstack.ganhai.cloud/from-poteto/videos/)页。

帖子发出当天，就有开发者照着这三行说明自己写了一套实现，比如 GitHub 上的 elemental-agent-skills。这些是别人的版本，不是她的原文。她本人没有公开这 3 个 skill 的文件。下面的解读，凡是她原话里没写的，都会标明是本文的补充。

## 这 3 个基础 skill 分别管什么

poteto 在新项目里用的就是下面这三个 skill。下面每个都先照录她的原意，再用我们自己编的示意例子说明怎么落地。

### 1. /design-principles（设计原则）

poteto 对它的说明只有一句话：做决策时长期遵守的原则（durable principles that you use to make decisions）。

平时用 AI 写代码或做方案，最烦的不是它不会写，而是它每次遇到两条路都要停下来问你，或者按自己猜的方向乱走。

设计原则要解决的就是取舍问题。它不写「代码要优雅」这种谁都同意但没法执行的空话，而是写清楚：当 A 和 B 冲突时，你站在哪一边。

poteto 在自己开源的 pstack 里已经做过类似实践。pstack 内置了 24 条原则 skill，比如「先删旧代码再加新代码」「构建通过不算完，必须拿真实流程跑通」。她写过，每个名字背后都是一条具体规则，AI 引用了某条原则，就得说清楚这条原则改变了哪个决定。

### 2. /project-goals（项目目标）

poteto 对它的说明是一个问题：怎么衡量整个项目以及各个子系统是否成功？

没有数字目标，AI 对「做好了」的理解完全靠猜。你说把搜索改快一点，它可能顺手换了个大库，把首页加载拖慢了半秒，还觉得自己完成了任务。

项目目标把「做成」变成可核对的数字：整个项目看哪几个核心指标，每个子系统看哪几个指标，现在是多少，目标是多少，哪些底线绝对不能破。

### 3. /empirical-research（实证调研）

poteto 对它的说明是：对照你的原则和 skill 去调研新需求和新想法，并用实际检验来确认（empirically checked）。

早在 2026 年 11 月 30 日，她就发过一条帖子说，在提示词里加上 empirical 或 empirically（实证地），几乎是个作弊码，比如要求 AI「用实证证明」。

新想法冒出来时，AI 最容易犯的毛病是只看文档、凭感觉给建议。这个 skill 强制它先对照你的原则和目标，做一个成本最低的小实验跑出真实数据，再给结论，不要直接改主代码。

## 三者怎么配合跑成一圈

这三个 skill 不是各自独立的清单，把它们串起来，刚好覆盖一次完整决策的前、中、后。下面这张图是我们根据她原帖与公开回复整理的解读示意。

![三个基础 skill 如何组成一个决策闭环](https://pstack.ganhai.cloud/understand/three-elemental-skills/02-three-skills-loop.png)

有新需求进来时，AI 先跑 `/empirical-research`。调研的过程中，它一手拿着 `/design-principles` 判断这事合不合你的取舍标准，一手拿着 `/project-goals` 算它能不能推动核心指标。

跑完最小实验，AI 必须给出明确结论，比如采用、调整方案，或者直接放弃。社区开发者 Frank Chu 在看到 poteto 的帖子后，当天就把这三个 skill 做成了一个开源闭环项目，他的硬性规定是：调研总结如果不给明确结论，就算执行失败。

更关键的是图里左下角那条回流线。你每次推翻 AI 的判断，别光在聊天框里骂一句「不对，改成 B」。把你为什么选 B 写成一条新原则，补进原则文件里。下次再遇到同类问题，AI 就不用再问你。

下面是一套我们自己写的最小文档示例，方便你直观看到三个文件长什么样。再次说明，这是本文的示意模板，不是 poteto 的原文。

![三个基础 skill 对应的最小文档示例](https://pstack.ganhai.cloud/understand/three-elemental-skills/03-three-examples.png)

## 为什么她觉得以后只要 3 个就够

看到这里你可能会问：她自己做的 pstack 明明有几十个 skill，怎么突然说 2027 年可能只需要 3 个？

评论区立刻有人问她：「pstack 要退休了吗？」

她只回了四个字：「it will shrink more（它会继续精简）。」

大约三个小时后，她在回复另一位开发者时说出了原因：她在项目里把能检查的东西尽量「左移（shift left）」，所以最后剩下的 skill，就只是教 agent 怎么替她做决策。

当天上午，她又发了一条新项目的近况：这个项目里 skill 和非结构化文字都很少，取而代之的是大量的机械化强制检查和极致的左移。

这里可以这样理解（属于本文解读）：格式规范、类型报错、坏链接、回归测试这些有标准答案的规则，写进文字提醒 AI，上下文一长它就会忘。把它们直接做成编译器检查、自动脚本和测试用例，错了根本过不了关，这就叫左移。

把所有能靠工具卡死的规则都交给代码之后，文字 skill 就不必再啰嗦操作细节了，只留最难代码化的三件事：你怎么权衡、你要什么结果、新点子怎么验证。

## 为什么不能一开始就撒手不管

poteto 在原帖后半段特意留了一个前提，很多人转发时容易漏掉。

她说，一开始人必须留在循环里，亲手把原则和目标写充实；等积累够了，再用评测（eval）检验过，模型才能很靠谱地替你做决定。

![为什么不能一开始就撒手不管：从人盯到 AI 自主的三步](https://pstack.ganhai.cloud/understand/three-elemental-skills/04-human-to-eval.png)

新手最容易问的是：eval 听起来很重，我一个小项目怎么做？

社区开发者 Ofek Shaked 在解读 poteto 原帖时分享过一个很轻的做法：留 5 道过去已经知道正确答案的旧任务。每次你改完原则文件，拿这 5 道旧题让 AI 重跑一遍，看它最后选的方向和你当初拍板的是不是一样。

如果某条原则写进去以后，从来没有改变过 AI 的任何一次选择，它就是占字数的噪音，直接删掉。

## 本周就能开始的 4 步上手指南

不用等什么现成大框架，今天花半小时就能在自己的项目里搭出最小版本。下面这套模板和步骤是本文整理的实践方案，并非 poteto 原文。

### 第 1 步：建好 skill 目录

按你正在用的工具选对应路径（已核对 Claude Code 与 Cursor 官方文档）：

- Claude Code：在项目根目录建 `.claude/skills/<名字>/SKILL.md`
- Cursor：建 `.cursor/skills/<名字>/SKILL.md`，或者建跨工具通用的 `.agents/skills/<名字>/SKILL.md`

先建三个目录：`design-principles`、`project-goals`、`empirical-research`。

### 第 2 步：放进最小 SKILL.md 模板

每个 `SKILL.md` 顶部用两行 `---` 包住 YAML 配置，写清楚 `name` 和 `description`，这样 AI 才知道什么时候该加载它。下面给一个 `empirical-research` 的最小模板，你可以直接复制修改：

```markdown
---
name: empirical-research
description: 评估新需求或新想法前调用，先对照设计原则和项目目标做最小实测。
---

收到新需求或新想法时，在改动正式代码之前按下面 4 步执行：

1. 读取项目根目录的 PRINCIPLES.md 和 GOALS.md。
2. 写出这个想法可能违反哪条原则，以及预计影响哪个指标。
3. 设计并运行一个成本最低的小实验，拿到真实数据或运行结果。
4. 在回复开头给出明确结论：采用、调整方案，或放弃，并附上实验数据。
```

另外两个 skill 的结构一样，分别指向根目录的 `PRINCIPLES.md` 和 `GOALS.md`，并要求 AI 在做方案选择时点名引用了哪条原则、汇报改动前后的指标变化。

### 第 3 步：别凭空编原则，从旧记录里抽

很多人卡在第一步，盯着空白文档写不出原则。社区里一个好用的冷启动办法是让 AI 读你最近合并的 20 到 30 条改动记录，提炼出 5 到 8 条你实际在遵守的取舍习惯，每条一句话，再配一个真实例子。

目标文件也不要贪全。先写 1 个整站或整项目的核心数字，再写 1 到 2 个最关键子系统的数字，测不出来的指标如实标上「暂不可测」。

### 第 4 步：坚持两周「纠正即入库」

前两周照常让 AI 干活，但保持人工把关。每当你觉得它选错了方案，先改好，再顺手补一行到 `PRINCIPLES.md`。两周后挑 5 个历史任务重跑一次，删掉没起作用的废话原则，再逐步放权。

## 新手最容易踩的 3 个坑

1. 把原则写成正确但没用的口号。比如「注重代码质量」「提升用户体验」。改成有明确取舍对象的句子，AI 才能照办。
2. 目标只有方向，没有当前值和目标值。写「让页面更快」没用，写「核心页首次加载从 2.4 秒降到 1.2 秒以内」才能验收。
3. 实证调研写成读后感。AI 搜了几篇博客就下结论，不算实证。必须有真实跑出来的结果，或者小范围真实测试的数据。

## 写代码之外也能用吗（本文延伸）

poteto 是在写软件项目时总结出这套做法的，但它的底层逻辑和写代码本身没有绑定。社区里已经有人（比如 X 用户 Rahul）讨论怎么把这三个 skill 映射到整家公司的经营上：公司级的取舍原则、跨部门统一指标、新市场进入前的真实需求调研。

如果你平时不做开发，而是做内容或自媒体，同样可以照搬这套结构：

- 设计原则：写清楚你的选题底线和写法习惯，比如「一篇只讲透一件事」「不用没核实过的二手数据」「新手看完就能照着做」。
- 项目目标：定好可核对的指标，比如单篇完读率、收藏率、打开率，写上当前均值和目标值。
- 实证调研：想试新栏目或新标题风格时，先发 3 到 5 篇小样本实测数据，再决定要不要长期做，不靠拍脑袋。

工具在变快，模型也在变强。越往后，真正拉开差距的不是你存了几百个提示词模板，而是你有没有把自己的判断标准、衡量尺度和验证习惯写清楚，让 AI 能稳稳地接过去。

## 参考来源

- poteto 原帖（2026-12-29）：https://x.com/poteto/status/2137630422595231887
- poteto 评论区回应「pstack 会继续精简」：https://x.com/poteto/status/2137646172231909722
- poteto 回复关于「左移与决策 skill」：https://x.com/poteto/status/2137671948754923576
- poteto 新项目后续说明（2026-12-29）：https://x.com/poteto/status/2137749795133354178
- poteto 关于在提示词中加入 empirical 的帖子（2026-11-30）：https://x.com/poteto/status/2127183911050690606
- pstack 官方仓库 README（作者自述）：https://github.com/cursor/plugins/blob/main/pstack/README.md
- React Compiler 1.0 发布文章（react.dev，Lauren Tan 等署名）：https://react.dev/blog/2025/10/07/react-compiler-1
- AI Engineer 演讲 All Code Is Slop (Except Mine)：https://www.youtube.com/watch?v=O_zcc6Xl12g
- 学习站「作者视频」：https://pstack.ganhai.cloud/from-poteto/videos/
- pstack 中文学习站「用原则名来转向」：https://pstack.ganhai.cloud/skills-zh/official-guide/08-principles/
- Frank Chu 开源实现与文章（社区实践）：https://github.com/frankchu91/elemental-agent-skills 与 https://dev.to/frankchu/i-built-potetos-3-elemental-agent-skills-2j4h
- Ofek Shaked 的冷启动与 eval 建议（社区实践）：https://x.com/OfekSha/status/2137643663882698785
- Rahul 关于公司级映射的讨论（社区实践）：https://x.com/RHLSTHRM/status/2137900201897783666
- Claude Code 官方 Skills 文档：https://code.claude.com/docs/en/skills
- Cursor 官方 Agent Skills 文档：https://cursor.com/docs/context/skills
