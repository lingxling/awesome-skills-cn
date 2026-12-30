---
name: fp-ts-react
description: 将 fp-ts 用于 React 的实用模式。适用于使用函数式编程模式构建 React 应用。包含特定版本的 React 模式，需要根据项目进行验证。
risk: safe
source: "https://github.com/whatiskadudoing/fp-ts-skills"
date_added: "2026-02-27"
license: MIT
license_source: "https://github.com/whatiskadudoing/fp-ts-skills/blob/b1c9eb70fc48aec470a98b3436d5fda4b338df3c/README.md"
license_attribution: "Adapted from whatiskadudoing/fp-ts-skills (skills/fp-react/SKILL.md). License declared in the upstream README."
---

# React 中的函数式编程

React 应用的实用模式。未经测试的集成草案；请验证外部 JSON 和请求生命周期行为。

## 详细指南

执行此技能前，请阅读[详细指南](references/detailed-guide.md)。其中保留了完整流程和参考资料。安全要求、前置条件和验证要求均须遵守。针对特定任务，请加载相关章节；要端到端完成任务，请通读整份指南。

## 适用时机

- 使用 fp-ts 构建 React 应用以实现类型安全的状态管理
- 处理数据获取中的加载/错误/成功状态
- 实现会累积错误的表单验证
- 在 React 18/19 或 Next.js 14/15 中使用函数式模式

---

## 各种情况该用什么

| 情况 | 使用 |
|-----------|-----|
| 值可能不存在 | `Option<T>` |
| 同步操作可能失败 | `Either<E, A>` |
| 异步操作可能失败 | `TaskEither<E, A>` |
| 需要加载/错误/成功 UI | `RemoteData<E, A>` |
| 包含多项验证的表单 | 使用验证 applicative 的 `Either` |
| 依赖注入 | Context + `ReaderTaskEither` |
| 使用 fp-ts 避免重新渲染 | `useMemo` 或 `fp-ts-react-stable-hooks` |

---

## 限制
- 仅在任务明确符合此技能范围时使用。
- 不要将输出视为针对特定环境进行验证、测试或专家审查的替代品。
- 如果缺少必需输入、权限、安全边界或成功标准，请停止并请求澄清。
