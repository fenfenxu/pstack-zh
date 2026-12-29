---
name: principle-separate-before-serializing-shared-state
description: "当并发 actor 可能写入同一文件、分支、键或状态对象时应用。先消除共享；仅当单一共享写入者是真实 invariant 时才在结构上串行化。"
disable-model-invocation: true
---

# 先分离，再串行化共享状态

当并发参与者可能写入同一个文件、分支、键或对象时，先判断他们是否需要共享对象，还是只是在发布彼此独立的信息。默认给每个参与者自己的文件、键、分支或状态目录，只在读取结果时合并。两个 worker 各自往同一个 `state.json` 写入一个字段，仍然是在共享修改。

只有当多个参与者确实必须写入同一目标时，才用结构来串行化访问，例如锁文件、单一写入者、分阶段执行或 compare-and-swap。指令和约定不能控制并发。先检查「我们需要一把锁」是不是设计问题。
