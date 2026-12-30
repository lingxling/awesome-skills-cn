---
name: fp-errors
description: 停止到处抛出异常——使用 Either 和 TaskEither 将错误作为值处理，让代码更简洁、更可预测
risk: critical
source: community
date_added: "2026-01-30"
version: 1.0.0
author: kadu
tags:
  - fp-ts
  - error-handling
  - either
  - task-either
  - typescript
  - validation
  - practical
license: MIT
license_source: "https://github.com/whatiskadudoing/fp-ts-skills/blob/b1c9eb70fc48aec470a98b3436d5fda4b338df3c/README.md"
license_attribution: "Adapted from whatiskadudoing/fp-ts-skills (skills/fp-errors/SKILL.md). License declared in the upstream README."
---

# 使用 fp-ts 处理错误的实用方法

此技能将教你如何处理错误，避免 try/catch 代码杂乱无章。没有学术术语，只有解决实际问题的实用模式。

核心理念：**错误只是数据**。不要把错误抛出去，然后寄希望于有人捕获；应将它们作为值返回，让 TypeScript 能够跟踪。

## 详细指南

执行此技能前，请阅读[详细指南](references/detailed-guide.md)。其中保留了完整流程和参考资料。安全要求、前置条件和验证要求均须遵守。针对特定任务，请加载相关章节；要端到端完成任务，请通读整份指南。

## 适用时机
- 需要用 `Either` 或 `TaskEither` 替换充斥异常的代码时。
- 任务涉及 TypeScript 中的验证、领域错误或更清晰的错误契约时。
- 需要面向真实应用代码的实用 fp-ts 错误处理指导时。

---

## 限制
- 仅在任务明确符合上述范围时使用此技能。
- 不要将输出视为针对特定环境进行验证、测试或专家审查的替代品。
- 如果缺少必需输入、权限、安全边界或成功标准，请停止并请求澄清。

## 类型与副作用边界

这些是彼此独立的片段，并非一个可编译模块：必须补充导入、领域类型和应用辅助函数。这里的 `FormData` 指包含 email/password/age 字段的自定义记录，并非浏览器的 FormData 类。在使用 `T.of` 的地方，将 Task 导入为 T；在批量片段中，将 Array 导入为 A。fp-ts 的 Either 仍可能被调用方忽略；返回类型并不会强制调用方检查它。`map`/`chain` 中的函数不得在显式包装的边界之外抛出异常，TaskEither 也不会自动捕获所有拒绝。

JSON 解析只能检查语法，`as T` 只做类型断言。两者都无法在运行时验证数据结构，应使用明确的数据模式解码未知数据。不要在身份验证/授权失败时使用默认用户回退。只对临时且幂等的操作重试；验证尝试次数为正整数、延迟为有限且有上限的值，并纳入 SDK 重试/截止时间。ApplyPar 会启动所有操作，遇到 Left 时不会取消其他操作；批量示例使用顺序任务，以避免无界并行删除。实际变更仍需授权、租户检查、幂等性和部分成功协调。不要在日志/UI 中暴露原始原因、凭据或提交的密码值。未执行 TypeScript 编译或服务操作。
