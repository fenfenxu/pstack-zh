### Autopilot-stack

运行 Autopilot-full playbook，但不要合并。

1. **在第 5 步停止于验证通过。** 每个 PR 在当前 head 上通过验证且 CI 变绿后，就停止并把 PR 交给操作者。交接后，未经操作者同意不得推送。每次 loop 巡检提示词都要点名本文件，确保遵守禁止合并的规则。
2. **只有 PR 基于另一个 PR 构建时才串成 stack。** 这是第 3 步唯一的例外。根据 `playbooks/opening-a-pr.md` 的 **Size and stacks**，把该 PR 的基础分支设为另一个 PR 的分支，而不是 trunk。第 2 步中，每个 PR rebase 到父 PR 分支；stack 根节点 rebase 到 trunk。底层 PR 出现新 head 时，重新整理其上方的 PR。若整理前后 `git patch-id` 不变，该 PR 保留原 verdict。

**回复：**逐个列出 PR 和它的 verdict，替代已合并事项。
