---
name: principle-foundational-thinking
description: "写逻辑前适用：选择核心类型与数据结构、编排 scaffold 与 feature 的顺序、问并发 actor 共享什么。先把数据结构做对，下游代码自然清晰。"
disable-model-invocation: true
---

# 基础思维

写逻辑前先把数据形状做对。尽早定义核心类型，追踪每种访问方式，并选择适合主要访问路径的数据结构。让结构保持 DRY，不必消除每一行重复。

在 actor 之间共享状态前，先问另一个 actor 并发修改时会怎样。如果答案不是「什么也不会」，就隔离状态。

先搭基础。能帮助后续每个阶段的东西（CI、测试、共享类型）要先做，但先删掉死代码。保持 commit 小而单一。
