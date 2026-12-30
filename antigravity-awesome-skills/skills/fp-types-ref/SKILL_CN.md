---
name: fp-types-ref
description: fp-ts 类型快速参考。适用于用户询问该使用哪种类型、需要 Option/Either/Task 选择建议，或需要 fp-ts 导入语句的情况。
risk: safe
source: community
date_added: "2026-03-06"
version: 1.0.0
tags: [fp-ts, typescript, quick-reference, option, either, task]
license: MIT
license_source: "https://github.com/whatiskadudoing/fp-ts-skills/blob/b1c9eb70fc48aec470a98b3436d5fda4b338df3c/README.md"
license_attribution: "Adapted from whatiskadudoing/fp-ts-skills (skills/quick-ref/fp-types-ref/SKILL.md). License declared in the upstream README."
---

# fp-ts 快速参考

## 适用时机
- 需要在 `Option`、`Either`、`Task`、`TaskEither` 或相关 fp-ts 类型之间做选择。
- 任务涉及导入、选择指导，或为 TypeScript 流程挑选合适的抽象。
- 需要常见 fp-ts 类型选择和模式的精简参考。

## 我应该使用哪种类型？

```
操作是异步的吗？
├─ 否：是否涉及错误？
│   ├─ 是 → Either<Error, Value>
│   └─ 否：值可能缺失吗？
│       ├─ 是 → Option<Value>
│       └─ 否 → 直接使用该值
└─ 是：是否涉及错误？
    ├─ 是 → TaskEither<Error, Value>
    └─ 否：值可能缺失吗？
        ├─ 是 → TaskOption<Value>
        └─ 否 → Task<Value>
```

## 常用导入

```typescript
// Core
import { pipe, flow } from 'fp-ts/function'

// Types
import * as O from 'fp-ts/Option'      // Maybe exists
import * as E from 'fp-ts/Either'      // Success or failure
import * as TE from 'fp-ts/TaskEither' // Async + failure
import * as T from 'fp-ts/Task'        // Lazy async; no typed error channel
import * as A from 'fp-ts/Array'       // Array utilities
```

## 单行模式

| 需求 | 代码 |
|------|------|
| 包装可空值 | `O.fromNullable(value)` |
| 默认值 | `O.getOrElse(() => fallbackValue)` |
| 值存在时转换 | `O.map(fn)` |
| 串联可选值 | `O.flatMap(fn)` |
| 包装 try/catch | `E.tryCatch(() => risky(), toError)` |
| 包装异步操作 | `TE.tryCatch(() => fetch(url), toError)` |
| 运行 pipe | `pipe(value, fn1, fn2, fn3)` |

## 模式匹配

```typescript
// Option
pipe(maybe, O.match(
  () => 'nothing',
  (val) => `got ${val}`
))

// Either
pipe(result, E.match(
  (err) => `error: ${err}`,
  (val) => `success: ${val}`
))
```

## 限制
- 仅在任务明确符合此技能范围时使用。
- 不要将输出视为针对特定环境进行验证、测试或专家审查的替代品。
- 如果缺少必需输入、权限、安全边界或成功标准，请停止并请求澄清。

## 参考范围

这些是 fp-ts 2.x 片段。请提供应用变量、类型、验证器和导入，并检查已安装的版本。`map` 不会捕获抛出的异常。`Task` 没有有类型的错误通道；未正确包装的 Promise 仍可能被拒绝。在可能失败的边界使用 `tryCatch`。

官方 API：[fp-ts 模块](https://gcanti.github.io/fp-ts/modules/)。
