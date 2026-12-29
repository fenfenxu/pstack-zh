---
name: architect
description: "写代码之前先画出类型、签名和模块结构，实现填进去的过程中也一直跟着。用于 /architect、「architect this」「design this」，或者一上来就写代码会把形态定错的不简单的工作。"
disable-model-invocation: true
---

# Architect

写代码之前，先追踪改动涉及的每个系统，再画出两种不同的设计（包括类型、签名和模块边界）。选出状态各有唯一归属、每项任务只有一种做法、调用方需要了解的信息最少的方案。同一种 workaround 反复出现时，重新设计，而不是继续打补丁。

大型或有争议的设计，交给 **arena** skill，而不是独自画草图。
