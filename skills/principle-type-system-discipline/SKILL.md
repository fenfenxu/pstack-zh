---
name: principle-type-system-discipline
description: "设计类型、审查函数签名或在任意静态类型语言中写代码时应用。使非法状态无法表示，标记语义原始类型，在边界解析外部数据，穷尽变体，从权威 schema 派生。"
disable-model-invocation: true
---

# 类型系统纪律

让编译器拒绝不可能的状态、含义不匹配的原始类型和未处理的变体。

- **为不同语义的原始类型分别定义类型。** 两个参数底层类型相同、含义却不同时，为它们分别定义类型。创建时验证一次。
- **外部数据解析前都没有类型。** JSON、RPC 载荷、CLI 参数、配置、环境变量和数据库行，都应在边界经过解析函数，转换成类型化模型。
- **从权威 schema 派生类型。** schema 文件定义数据形状时，从它派生类型，不要另写一份。

TypeScript 语法见 `typescript-best-practices` skill。
