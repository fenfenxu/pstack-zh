---
name: setup-pstack
description: 配置 pstack 各角色使用的模型及推理预算。检测可用模型并写入始终生效的规则以覆盖 skill 默认值。用于 /setup-pstack、「configure pstack models」「pstack budget」，或更改 pstack 模型选择时。
---

# Setup pstack

写入 `~/.cursor/rules/pstack-models.mdc`，一条始终生效的规则，按角色设置 pstack 模型。

## 步骤

### 1. 检测可用模型

枚举本 session 中可传给 `Task` 子 agent 的 model slug。这是最可靠的来源。若 Cursor 还暴露列出用户 entitled 模型的 models API 或 CLI，优先用它以求完整。若检测不到任何 slug，请用户粘贴其可用的 slug。切勿写入未确认可用的真实 slug。别名 `inherit-parent` 与 `auto` 始终有效，尽管它们不是检测到的 slug。

### 2. 加载当前状态

默认角色到模型的映射即下方步骤 5 的规则形态。若 `~/.cursor/rules/pstack-models.mdc` 已存在，读取它，将其 `# budget` 行与各 role 值视为当前选择。否则从默认开始。步骤 5 中不存在的 role 行（如 `how explorer` 或 `why investigators`）来自已退役 role，删除。

旧版默认值曾先后使用其他 Gemini 模型和 `gemini-4-neon-high` 作为评审组席位。因此，在任何 rule 中，panel role（`arena runners`、`arena cross-judge pool`、`interrogate reviewers`）里的 `gemini-4-neon-high`，以及除 `gemini-4-neon-*` 以外的 `gemini-4-*` 条目，都属于旧默认值。将它们逐一改为 `gemini-4-neon-xhigh`。其他级别的 Gemini 4 Neon 条目属于用户选择，保留不变。告诉用户替换了哪些条目。

没有 `# defaults: 3` 行的规则来自旧版 setup。旧版会给每个 role 都写一行，因此其中有些值是旧默认值，不是用户选择。步骤 3 前替换以下值：

- `arena cross-judge pool` 中恰有一个 `claude-fable-*`、一个 `claude-opus-*` 和一个 `gemini-*` 条目的列表（顺序不限），改用步骤 5 的列表。Fable 与 Opus 属于同一供应商，因此 Fable 只能在 Opus 也能担任 judge 时参与。
- `# budget: unlimited` 改为 `large`，因为没有 role 会超过 `xhigh`。
- 若规则也没有 `# defaults: 2`，旧 slug 指匹配 `grok-*` 的 slug。`feature, refactoring`、`bug-fix`、`perf-issue`、`hillclimb` 或 `swarm workers` 中的旧 slug，改为步骤 5 的默认值。`arena runners`、`arena cross-judge pool`、`interrogate reviewers` 中恰有一个 `claude-opus-*` 和一个旧 slug 的列表，改用步骤 5 的列表。其他列表中的每个旧 slug 都改为 `claude-opus-5-5-high-fast`。

其余值都视为用户选择并保留，包括其他 role 中的旧 slug，以及所有 `inherit-parent` 或 `auto`。告诉用户替换了哪些值。

### 3. 预算、映射与确认

**(a) 询问预算。** 优先用 AskQuestion，不用自由文本。提供下列三个选项，标签须完全一致；若规则中已有预算则点明当前预算。没有规则时，说明 `large` 与 skill 默认值一致。

- `large — xhigh reasoning`
- `medium — high reasoning`
- `small — medium reasoning`

**(b) 应用预算。** 从 skill 默认值构建工作表；重跑时保留你按模型族、列表或别名（`inherit-parent`、`auto`）改过的 role。模型族按 **arena** skill 的 Phase A 定义，Fable 属于独立模型族。每个 role 有一个目标 effort，即默认值按预算调整后的 effort。`large` 保持不变，`medium` 降低一级，`small` 降低两级，阶梯为 `xhigh` > `high` > `medium` > `low`。没有 role 会超过 `xhigh`，到达最低级别后保持不变。大多数默认值为 `xhigh`，各预算标签说明对应级别。把该 role 中每个真实 slug（包括 panel 条目）的 effort token 设为目标级别。effort token 是最后一个 token，或末尾 `fast` 前的 token。若结果不是检测到的 slug，使用同族中不高于目标级别的最高 detected slug，否则将该 role 标为需选择。`inherit-parent` 和 `auto` 不变。因此 `medium` 会把 `claude-opus-5-5-xhigh-fast` 改为 `claude-opus-5-5-high-fast`，把 `claude-opus-5-5-high-fast` 改为 `claude-opus-5-5-medium-fast`；`small` 会把它们分别改为 `claude-opus-5-5-medium-fast` 和 `claude-opus-5-5-low-fast`。Opus 5.5 始终使用 `-fast` slug，因此所有 Opus 5.5 值都以 `-fast` 结尾。Fable 5.2 和 Gemini 没有 fast slug，不要写入。Gemini 4 Neon 的 slug 从 `low` 到 `xhigh`，没有 `max` 或 `fast`。它的默认席位使用顶级 slug `gemini-4-neon-xhigh`。panel role 中的 Gemini 4 Neon 条目按该 role 自己的目标级别调整：`large` 保持 `gemini-4-neon-xhigh`，`medium` 写入 `gemini-4-neon-high`，`small` 写入 `gemini-4-neon-medium`。

**(c) 展示 role 并确认。** 展示每个 role 及其模型，将 detected 集合外的真实 slug 标为需选择。同时列出步骤 2 删掉的行。问是否按现状接受或改特定 role，选项为 不高于 `xhigh` 的 detected 模型加 `inherit-parent` 与 `auto`（二者均表示该 role 跑在父聊天模型上，Auto 用户借此保持 Auto）。优先 AskQuestion。panel role（arena runners、interrogate reviewers）的值为列表，每个条目 spawn 一个子 agent，含别名条目，列表长度即数量。`arena cross-judge pool` 也是列表，但 Arena 只运行一个 judge。它按列表顺序尝试不同于父模型供应商的值，所以应按偏好排序。Fable 和其他 Claude 模型属于同一供应商。`inherit-parent` 或 `auto` 不会担任 judge。`swarm workers` 是每个 worker 的默认模型，除非 race 或 comparison 为各 arm 指定其他模型。

### 4. 校验

写入的每个真实 slug 须在 detected 集合内，且不高于 `xhigh`。`inherit-parent` 与 `auto` 始终通过。若所选真实 slug 不可用，停止并再次询问。

### 5. 写入规则

写入 `~/.cursor/rules/pstack-models.mdc`，`alwaysApply: true`，包含 `# defaults: 3` 行和 `# budget` 行，后者写所选标签及其对应 effort，每个 role 一行，标签与 poteto-mode 一致。覆盖整个文件使重跑幂等。形态：

```
---
description: pstack per-role model choices (overrides skill defaults)
alwaysApply: true
---
# pstack model configuration. One line per role. Delete a line to fall back to the skill default.
# `inherit-parent` or `auto` as a value: the role runs on the parent chat model (omit Task `model` and spawn `generalPurpose`). Alias entries in a panel list still count toward its fan-out.
# defaults: 3
# budget: large (xhigh)
feature, refactoring: claude-opus-5-5-xhigh-fast
bug-fix: claude-opus-5-5-xhigh-fast
perf-issue: claude-opus-5-5-xhigh-fast
hillclimb: claude-opus-5-5-xhigh-fast
judgment and prose: claude-opus-5-5-xhigh-fast
arena runners: claude-fable-5-2-high, claude-opus-5-5-high-fast, gemini-4-neon-xhigh
arena cross-judge pool: claude-opus-5-5-high-fast, gemini-4-neon-xhigh
swarm workers: claude-opus-5-5-high-fast
interrogate reviewers: claude-fable-5-2-high, claude-opus-5-5-high-fast, gemini-4-neon-xhigh
```

### 6. 确认

告知用户规则已写入，对新 session 生效。重跑本 skill 会更新它。

### 7. 提供 verification skill（可选）

检查项目是否有驱动真实应用作证明的方式（`verify-*` skill 或现有 harness）。若无，提供一次：「要不要项目本地 verification skill，让 agent 像用户一样驱动应用并证明改动有效？我可以用 /create-verification-skill 生成。」若同意，调用 `/create-verification-skill`（解析 pstack 安装位置：workspace、user 或 plugin）。若否，继续，不反复推销。

### 8. 提供 formal verification skill（可选）

检查项目是否已有 formal verification skill（对代码跑模型检查器、证明或其他验证器的项目 skill）。若无，提供一次：「要不要一个 formal verification skill，让 agent 能证明代码的某个关键性质在所有范围内的情形下都成立，而不只是测试覆盖到的那些？我可以用 /create-formal-verification-skill 生成。」若同意，调用 `/create-formal-verification-skill`（解析 pstack 安装位置：workspace、user 或 plugin）。若否，继续，不反复推销。
