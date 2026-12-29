---
name: ddd-tactical-patterns
description: "在代码中应用 DDD 战术模式，使用实体、值对象、聚合、仓储和领域事件明确表达不变量。"
risk: safe
source: self
tags: [ddd, tactical, aggregates, value-objects, domain-events]
date_added: "2026-02-27"
license: MIT
license_source: "https://github.com/sickn33/agentic-awesome-skills/blob/06ed188143e36eedde2d711f2fc0860a8e3a4ae7/LICENSE"
license_attribution: "Original guide by rcigor in PR #98 under the MIT terms in effect on acceptance. Retain LICENSE. Later AAS prose and third-party material have separate terms."
---

# DDD 战术模式

## 适用场景

- 将领域规则转化为代码结构。
- 设计聚合边界和不变量。
- 将贫血模型重构为富含行为的领域对象。
- 定义仓储契约和领域事件边界。

## 不适用场景

- 仍在定义战略边界。
- 任务仅涉及 API 文档或 UI 布局。
- 引入完整 DDD 的复杂度并不合理。

## 指引

1. 先识别不变量，再围绕它们设计聚合。
2. 将经过验证的概念建模为不可变值对象。
3. 将领域行为放在领域对象中，而不是控制器里。
4. 对有意义的状态转换发出领域事件。
5. 将仓储边界保持在聚合根处。

如需详细检查清单，请打开 `references/tactical-checklist.md`。

## 示例

```typescript
class Order {
  private status: "draft" | "submitted" = "draft";

  submit(itemsCount: number): void {
    if (!Number.isInteger(itemsCount) || itemsCount <= 0) throw new Error("Order cannot be submitted empty");
    if (this.status !== "draft") throw new Error("Order already submitted");
    this.status = "submitted";
  }
}
```

## 限制

- 此技能不定义部署架构。
- 此技能不选择数据库或传输协议。
- 应结合不变量覆盖测试模式使用。
