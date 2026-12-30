---
name: fp-pipe-ref
description: pipe 和 flow 快速参考。适用于用户需要串联函数、组合操作或在 fp-ts 中构建数据流水线的情况。
risk: none
source: community
date_added: "2026-03-06"
version: 1.0.0
tags: [fp-ts, pipe, flow, composition, quick-reference]
license: MIT
license_source: "https://github.com/whatiskadudoing/fp-ts-skills/blob/b1c9eb70fc48aec470a98b3436d5fda4b338df3c/README.md"
license_attribution: "Adapted from whatiskadudoing/fp-ts-skills (skills/quick-ref/fp-pipe-ref/SKILL.md). License declared in the upstream README."
---

# pipe 和 flow 快速参考

## pipe——转换一个值

```typescript
import { pipe } from 'fp-ts/function'

// pipe(startValue, fn1, fn2, fn3)
// = fn3(fn2(fn1(startValue)))

const result = pipe(
  '  hello world  ',
  s => s.trim(),
  s => s.toUpperCase(),
  s => s.split(' ')
)
// ['HELLO', 'WORLD']
```

## flow——创建可复用的流水线

```typescript
import { flow } from 'fp-ts/function'

// flow(fn1, fn2, fn3) returns a new function
const process = flow(
  (s: string) => s.trim(),
  s => s.toUpperCase(),
  s => s.split(' ')
)

process('  hello world  ') // ['HELLO', 'WORLD']
process('  foo bar  ')     // ['FOO', 'BAR']
```

## 适用场景
| 用法 | 适用时机 |
|-----|------|
| `pipe` | 现在转换一个特定值 |
| `flow` | 创建可复用的转换 |

## 与 fp-ts 类型一起使用

```typescript
import * as O from 'fp-ts/Option'
import * as A from 'fp-ts/Array'

// Option chain
pipe(
  O.fromNullable(user),
  O.flatMap(u => O.fromNullable(u.email)),
  O.getOrElse(() => 'no email')
)

// Array chain
pipe(
  users,
  A.filter(u => u.active),
  A.map(u => u.name)
)
```

## 常见模式

```typescript
// Data last enables partial application
const getActiveNames = flow(
  A.filter((u: User) => u.active),
  A.map(u => u.name)
)

// Reuse anywhere
getActiveNames(users1)
getActiveNames(users2)
```

## 限制
- 仅在任务明确符合此技能范围时使用。
- 不要将输出视为针对特定环境进行验证、测试或专家审查的替代品。
- 如果缺少必需输入、权限、安全边界或成功标准，请停止并请求澄清。

## 参考范围

这些是 fp-ts 2.x 片段。请提供应用变量、类型、验证器和导入，并检查已安装的版本。`map` 不会捕获抛出的异常。`Task` 没有有类型的错误通道；未正确包装的 Promise 仍可能被拒绝。在可能失败的边界使用 `tryCatch`。

官方 API：[fp-ts 模块](https://gcanti.github.io/fp-ts/modules/)。
