---
name: interrogate
description: "用于「interrogate」「adversarial review」「multi-model review」「challenge this」「stress test this code」「find blind spots」或「tear this apart」。几个 LLM 评审者从互不相关的角度挑战改动。"
disable-model-invocation: true
---

# Interrogate

对抗者尝试击破一项改动或设计。只有运行结果证明的问题才会保留。报告这些问题，不要应用修复。

## 框定范围

范围以用户指定的内容为准。用户没有指定时，范围是从基础分支合并基点到工作树的分支 diff。用 **in-your-own-words** skill，根据用户消息、提交和 PR 描述重述意图。意图不清楚时，询问用户。

## 并行评审

执行 **arena** skill 的阶段 A 第 3、4 步和阶段 B，并做四项调整。用 `interrogate reviewers` 这一行代替 `arena runners`。把范围内未提交的改动复制到每个 worktree。每个对抗者都使用 `generalPurpose`。把范围、意图和以下说明交给每个对抗者，代替 arena 的任务和理由：

> 击破这项改动。每个问题都要通过针对真实代码的运行来证明，例如失败的测试、复现脚本，或显示错误行为的命令输出。对于设计或计划，运行原型或探查当前代码树。把复现材料留在自己的 worktree。每个问题都报告标题、确切命令、命令输出，以及意图要求的输出。没有运行验证的问题不要写入。样式、命名、结构，以及只有未来改动才会造成的风险，都不算。没有发现问题也是有效结果。

## 验证

按 arena 阶段 F 重新运行每个问题的命令。只有输出显示故障，而且该故障违背意图时才保留。其余问题都删除。合并根因相同的问题。

跳过 arena 阶段 C、D、E。对抗者会发现不同故障，因此 verdict 要保留每一项已验证的问题，而不是某个对抗者的完整列表。

## 输出

- **意图**：重述后的意图。
- **问题**：每项已验证问题都写明命令、输出、它如何违背意图，以及发现它的对抗者。没有符合条件的问题时，写「没有已验证的问题」。
- **删除项**：逐个对抗者说明删除的问题数量和原因。
