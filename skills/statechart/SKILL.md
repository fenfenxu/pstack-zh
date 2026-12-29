---
name: statechart
description: "从 TLA+ 模型把用户看到的行为画成 Mermaid 状态图：状态正常的标灰，仍有错的标红，修好的标绿，TLC 发现的每个 bug 画成一条编号路径。用于 /statechart、「给 PM 看这个 bug」，或把商定好的图变成 TLA+ 骨架。"
disable-model-invocation: true
---

# Statechart

用操作者的表达，画出 TLA+ 系统如何转换状态，或 Lean 4 证明如何成立。

## 运行

`scripts/statechart` 会使用 Node 22.18 到 22.x、Node 23.6 或更高版本、Bun 1.1.5 或更高版本，或 Deno 2.0 或更高版本运行 `scripts/statechart.ts`。原生 Windows 上，使用 Node 22.18 到 22.x 或 Node 23.6 或更高版本运行 `node --disable-warning=ExperimentalWarning <skill dir>/scripts/statechart.ts`。第一个位置参数选择 TLA+ 或 Lean 4 模式。两种模式下，`--out DIR` 都必须是新目录或空目录。

### TLA+ 模型

在仓库外的临时目录中编写 TLA+ 规格和配置，然后运行：

```sh
<skill dir>/scripts/statechart SPEC.tla [--config FILE] [--view FILE] [--out DIR]
```

首次运行 TLA+ 时，mise 会安装 TLC 和 Java，需要网络连接。`--tactics` 只适用于 `.lean` 文件；输入 `.tla` 时会以状态码 2 退出。

### Lean 4 证明

对 Lean 固定为 `v4.34.1` 的 `.lean` 文件运行，也可以使用没有 `lean-toolchain` 的独立 `.lean` 文件：

```sh
<skill dir>/scripts/statechart FILE.lean THEOREM [--view FILE] [--tactics] [--out DIR]
```

- `THEOREM` 可写完整声明名，或写 `FILE.lean` 中唯一匹配的点分后缀。不安全声明和非定理定义会以状态码 2 退出。
- 将 `--out` 指向仓库外的临时目录，让图表不进入当前检出目录。省略时，输出写入 `FILE.lean` 旁的 `<short-theorem>-proof`。目录必须不存在或为空。
- `--view FILE` 会将纯英文说明视图应用到 `lemmas.mmd` 和 `proof.mmd`。
- `--tactics` 会在 `proof.mmd` 方框中显示 Lean 原始 tactic 行。
- `--config` 仅适用于 TLA+ 规格，输入 `.lean` 时会以状态码 2 退出。
- 工具链依次检查 `LEAN_SYSROOT`、包根目录 `PATH` 上的 `lean` 和 `lake`，然后尝试通过 mise 安装固定版本 `v4.34.1` 的 `http:lean`。每个解析出的二进制都必须报告 `v4.34.1`；其他固定版本或二进制版本会以状态码 2 退出。
- 在 Lake 包中运行时会就地调用 `lake setup-file`。该命令会写入被 git 忽略的 `.lake/` 目录；包中没有 `lake-manifest.json` 时还可能创建它。先把 Lake 包复制到临时目录，避免 `.lake/` 写入当前检出目录。

## TLA+ 工作流程

### 编写规格

- 把操作者认可的每条规则写成 `INVARIANT`。规则可以检查界面、结果、存储值或消息。补上规则所需的变量，不要为了让规则成立而弱化它。
- 把 `Next` 写成各个动作的析取，例如 `YouPressPlay \/ YouPressStop`。否则 TLC 会把每一步都命名为 `Next`。
- 没有后续动作的状态会违反 `NoDeadlock`，即使它是正确的结束状态也一样。如果 INVARIANT 或 PROPERTY 已经使用该名称，规则就是 `CHECK_DEADLOCK`。在 `Next` 中添加一个只在结束状态成立且不改变状态的动作，例如 `Done == phase \in {"paid", "failed"} /\ UNCHANGED vars`，并在 `step()` 中为它添加标签。

### 选择 TLA+ 图表

把操作者使用的状态标签、箭头标签、阶段、颜色和标题放进 `--view FILE` 模块。模块导出的 `state(vars)` 决定图表形状：

- 字符串：`export const state = (v) => (v.paid ? "Paid" : "Paying");`
- 数组：`export const state = (v) => v.main.split(".");`
- 对象：`export const state = (v) => ({ Playback: v.playback, Volume: v.volume });`

状态标签写操作者看到或关心的内容，例如「Paying」或「Lease held, write pending」，不要放变量名。`vars` 中的 TLA+ 序列是以 1 为键的对象，因此 `v.pc[1]` 对应 `pc[1]`。集合是数组。

导出 `step(action, from, to)`，根据 TLC 动作名及动作前后的 `vars` 标记箭头。标签写操作者看到的事件，例如「you press play」或「the connect fails」，不要写代码名或 TLA+ 动作名。图表转换结果相同的动作使用同一标签，共用一条箭头。

步骤有前置条件时，在标签末尾用操作者的话加方括号，例如 `you press play [while the file loads]`。区域图中省略其他区域的条件，命令会自动添加，例如 `[when Offline]`；自定义方括号会覆盖自动条件。未显示的值决定目标状态时，在标签中写出结果，例如「roster 读取失败」。

view 还可以导出三个可选属性：

- `group(vars)` 返回阶段名。图表状态对应的模型状态属于不同组时，不着色。
- `colors` 将组名映射到 `blue`、`orange`、`purple`、`yellow`、`teal`、`tan` 或 `pink`。
- `title` 设置图表标题。

确保 `state()`、`group()` 和 `step()` 只依赖各自的参数。命令对每个模型状态最多调用一次 `state()` 和 `group()`，对每个步骤最多调用一次 `step()`，图表和 `report.md` 会复用结果。

图表会省略状态标签不变的步骤。如果操作者需要看到该步骤，就拆分标签。

图表尽量控制在 20 条箭头以内。先让 `state()` 返回更粗略的标签，把行为相同的值合并，省略操作者不需要的细节。保留每条 bug 路径上的状态和每个标记。合并会把 `breaks` 状态变成 `mayBreak` 时，就隐藏了规则在哪里被违反。不要合并违反不同规则的状态。如果图仍太复杂，可以让 `step()` 对操作者不需要的步骤返回 `null`，例如所有状态都会发生的重置，或重复表达其他箭头的步骤。隐藏步骤时要遵守以下规则：

- 每个图表状态都必须能从起始状态沿箭头到达。
- 模型中有后续步骤的每个图表状态，都至少保留一条出箭头。
- 同一箭头的步骤要么全部隐藏，要么全部保留。只隐藏其中一部分会缩窄它的条件。
- 在交接中说明图表隐藏了哪些步骤。

### 阅读 TLA+ 报告

- 违反规则的状态在图中使用 `breaks` 类。只有部分模型状态违反规则时使用 `mayBreak`。Legend 会为每个标记列出规则。多个规则同时违反时会在一个标记中列出，因此交接中要说明哪个状态违反哪条规则。区域图中，每种包含该区域状态的组合都可能违反规则时，该状态会获得标记。如果某种组合可能违反规则，但组合中的状态都没有标记，则组合中的每个状态都会获得标记。
- TLC 会继续探索违反规则的状态，因此图中也会显示 bug 之后的状态。
- TLC 会继续探索 bug，因此状态数没有上限的模型可能永不结束。请缩小常量，或添加 CONSTRAINT。
- 使用 VIEW 或 SYMMETRY 时，TLC 会把视为相同的状态计为一个状态，图中也只画一个。箭头可能指向该状态，而非步骤实际到达的状态；报告会说明这一点。
- TLC 会检查 CONSTRAINT 或 ACTION_CONSTRAINT 之外状态的规则，但不会探索这些状态，也不会检查其死锁。如果规则的最短路径结束在这种状态，图会画出该状态，报告会给出路径，但不会画出边界之后的其他状态。此类状态中的死锁不会显示。TLC 也会检查 ACTION_CONSTRAINT 排除步骤之后的规则，即使它通过其他路径到达下一状态也是如此。规则的最短路径以这种步骤结束时，图会画出该步骤。
- 命令用原样配置和一个 worker 运行 TLC 检查规则。规则被违反时，命令会移除该规则并重新运行，直到没有规则被违反。首次出现违反后，每次运行最多检查 100,000 个不同状态，避免大型模型无限运行。运行达到上限或因错误停止时，报告会在「Rules not checked」下列出未检查的规则，图中不会标记它们。未检查的规则可能成立，也可能被违反。要检查它们，请从配置中移除已违反规则，或缩小模型。此上限会加入一个改变 TLC 变量顺序的模块，因此属性的反例可能不同于不设上限时的反例。
- `tlc.out` 是 TLC 在原配置上的输出。如果图没有显示某条违反规则的 bug 路径，`tlc-RULE.out` 是找到该问题的运行输出。普通 TLC 可能会重复打印第一条警告；本命令读取的 `tlc.out` 只显示一次，因为 TLC 会从读取的输出中省略第二份。只有 Java 使用 `-XX:+UseParallelGC` 时才会这样，因为否则 TLC 的第一条警告会建议设置该参数，且只打印一次。

## Lean 4 工作流程

一次命令只 elaboration 一次 `FILE.lean`，并在 `--out` 中最多写入四个文件：

- `lemmas.mmd`：角度一，引理依赖流程图（`flowchart TD`），最多 60 个节点。默认先显示引理 docstring 摘要，再显示短名称；摘要会按词或分句边界截断。图例注明 `Arrows mean uses`。实线会跨过编译器辅助项，点线 `via def` 会跨过用户定义、opaque 或 inductive。粗线表示最短未证明路径。
- `proof.mmd`：角度二，证明树（`flowchart TD`）。定理含 tactic 步骤时才生成，最多 40 个方框。默认省略类型和绑定变量前缀及原始 tactic 脚本；常见 Lean case 标签会改成通俗英文，嵌套分支会省去重复的父前缀（如 `mp.`），并显示论断、新局部假设、调用的引理和结果（`Proven`、`Unproven gap (sorry)`、`Failing step`、`Open goal`、`Depends on unproven gap`）。使用 `--tactics` 可在方框中显示原始 tactic 行。
- `report.md`：审查结论、最短未证明路径、完整公理列表、未截断的假设、目标和各方框的 tactic 脚本、引理陈述，以及限定到目标定理的 Lean 诊断。
- `facts.json`：由 `scripts/lean/Extract.lean` 写入的版本化 JSON（`format: 1`）。

### 编写 Lean 4 view

在 `--view FILE` 模块中提供通俗英文标题、论断摘要、分组名和分支说明：

- `title`：字符串，或 `{ lemmas?: string, proof?: string }`。
- `lemma(info)`：返回通俗英文字符串、`{ label, group?, hide? }`、`null`（隐藏干净的底层 plumbing 引理），或 `undefined`。
- `group(info)`：返回通俗英文子图标题（替换原始模块名）、`null` 或 `undefined`。
- `branch(info)`：为证明树节点返回通俗英文字符串，或 `{ label, detail? }`。`info` 包含稳定的 `id`（`"root"`、`"root.0"` 等）、`goal`、`newHyps`、`tactics`、`lemmas`、`status`、`caseTag`、`rawCaseTag`、`depth`、`isRoot`、`isLeaf` 和 `times`。当 `times > 1` 折叠了目标不同的分支时，`info.goal` 为空字符串，`info.newHyps` 为空。
- `caseLabel(tag, info)`：为分支拆分返回通俗英文边标签，或 `undefined`。

编译器会执行三条健全性规则：

- 视图不能隐藏目标定理、含 `sorry` 或失败步骤的节点、自定义公理、原生计算节点，或依赖未证明缺口或公理的引理。尝试隐藏时会以状态码 2 退出。
- 视图不能更改信任类别，也不能把未证明分支改成绿色。状态类、红色或琥珀色形状、粗边和信任徽标始终由 Lean 事实决定。
- 视图隐藏干净的辅助引理时，编译器会跨过它补上传递依赖边，保留所有公理以确保 `checkAxioms` 与 `Lean.collectAxioms` 结果一致，并在图例和 `report.md` 中注明隐藏数量。交接时说明视图隐藏了哪些辅助引理。

### 退出状态和信任边界

- 退出状态 `0`：封闭证明，最多依赖 `propext`、`Classical.choice` 和 `Quot.sound`。
- 退出状态 `1`：审查发现问题（`sorry`、目标定理中的失败步骤、开放目标、未检查的原生代码，如 `native_decide` 或 `Lean.ofReduceBool`，或自定义公理）。
- 退出状态 `2`：参数无效、`--view` 导出错误或违反健全性规则、不支持的 Lean 固定版本、带 `module` 头的文件、定理缺失或有歧义，或硬性不变量失败（`checkAxioms` 或 `checkTree`）。
- 退出状态 `130` 或 `143`：`SIGINT` 或 `SIGTERM` 中止运行、终止 worker 进程组，并且没有写入文件。

tactic 提取会 elaboration 包代码，因此 Lean 图表用于解释证明，不能替代独立构建或公理验证门禁。

## 展示图表

用 `mermaid` 代码块展示 TLA+ 的 `chart.mmd`，或 Lean 4 的 `lemmas.mmd`（先展示）和 `proof.mmd`（可选深入查看）。TLA+ 图表上限为 500 个状态，按 TLC 在原配置中的统计计数。超过上限时只画 bug 路径；没有违规规则时不会生成 `chart.mmd`。命令仍会检查每条规则，`report.md` 会列出状态数和每条 bug 路径。缩小模型即可绘制完整图表。

用户需要图片，或图表太大而难以阅读时，按 `references/render.md` 用 Pele 渲染。除非用户要求，否则不要使用其他渲染器。

## 交接

把每张图、Mermaid 文本，以及将文件重新生成到新 `--out` 目录的命令交给操作者。

TLA+ 模型描述代码时，对照真实代码逐步重放每条 bug 路径，可以用测试或现场复现，每个动作对应一步。bug 没有发生时，先认为模型有误，直到证明并非如此。
