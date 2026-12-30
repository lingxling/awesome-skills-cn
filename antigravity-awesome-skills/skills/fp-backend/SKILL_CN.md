---
name: fp-backend
description: 使用 fp-ts、ReaderTaskEither 和函数式依赖注入进行 Node.js/Deno 后端开发的函数式编程模式
risk: critical
source: community
date_added: "2026-03-06"
version: 1.0.0
author: kadu
tags:
  - fp-ts
  - typescript
  - backend
  - functional-programming
  - node
  - deno
  - dependency-injection
  - reader-task-either
license: MIT
license_source: "https://github.com/whatiskadudoing/fp-ts-skills/blob/b1c9eb70fc48aec470a98b3436d5fda4b338df3c/README.md"
license_attribution: "Adapted from whatiskadudoing/fp-ts-skills (skills/fp-backend/SKILL.md). License declared in the upstream README."
---

# fp-ts 后端模式

使用 fp-ts 构建类型安全、可测试后端服务的函数式编程模式。

## 版本与执行范围

固定 fp-ts、TypeScript、框架和 Prisma 的版本；这些片段省略了应用类型/辅助函数，不构成可编译的软件包。fp-ts 的 TaskEither 只表示由其适配器包装的错误；抛出的异常或被拒绝的 Promise 仍需处理。Deno 需要显式的 npm/运行时配置，Node API 不会自动兼容。采用这些模式前，请针对真实适配器验证副作用和错误路径。

## 详细指南

执行此技能前，请阅读[详细指南](references/detailed-guide.md)。其中保留了完整流程和参考资料。安全要求、前置条件和验证要求均须遵守。针对特定任务，请加载相关章节；要端到端完成任务，请通读整份指南。

## 适用时机
- 使用 fp-ts 构建或重构 Node.js 或 Deno 后端时。
- 任务涉及依赖注入、服务组合，或通过 `ReaderTaskEither` 表达有类型的后端错误时。
- 需要函数式后端架构模式，而非孤立的工具代码片段时。

## 限制
- 仅在任务明确符合上述范围时使用此技能。
- 不要将输出视为针对特定环境进行验证、测试或专家审查的替代品。
- 如果缺少必需输入、权限、安全边界或成功标准，请停止并请求澄清。
