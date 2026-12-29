---
name: how
description: "用于「how does X work」、改东西之前的代码走读，以及代码该放哪、归谁管、属于哪一层这类问题（「where should this live」「which package owns this」「is this the right layer」）。讲解子系统架构、运行时流程，以及上手所需的心智模型。想知道动机，用 why。"
disable-model-invocation: true
---

# How

探索代码库，回答「X 是怎么工作的」这类问题。

如果范围不明确，先说明你的理解，再开始探索。用户可以纠正方向。

## 1. 讲解

启动一个 `subagent_type: generalPurpose`、`readonly: true` 的 Task 子代理，让它一次完成探索和讲解。提供用户的问题和以下说明：

> 你要为资深工程师写一份架构说明。探索代码库，并写出一份说明，让不熟悉这部分的资深工程师读完后建立扎实的心智模型，足以自信地开始工作。你只能只读访问代码库。

## 2. 呈现

呈现子代理的输出。可以为清晰度或补充对话上下文做少量编辑。不要大幅改写。
