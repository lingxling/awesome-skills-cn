---
name: go-concurrency-patterns
description: 掌握 Go 并发，包括 goroutine、channel、同步原语和 context。适用于构建并发 Go 应用、实现工作池或调试竞态条件。
risk: safe
source: community
date_added: "2026-02-27"
license: MIT
license_source: "https://github.com/rmyndharis/antigravity-skills/blob/a5dc5cf1a5f148e40374cef5d47e7c3b5575fdcf/LICENSE"
license_attribution: "Adapted for AAS from rmyndharis/antigravity-skills (skills/go-concurrency-patterns/SKILL.md). The bundled MIT notice includes the updated upstream credits."
---

# Go 并发模式

Go 并发的生产级模式，包括 goroutine、channel、同步原语和 context 管理。

## 适用时机

- 构建并发 Go 应用
- 实现工作池和流水线
- 管理 goroutine 生命周期
- 使用 channel 通信
- 调试竞态条件
- 实现平稳关闭

## 不适用时机

- 任务与 Go 并发模式无关
- 你需要的领域或工具超出此技能范围

## 指令

- 明确目标、约束和必需输入。
- 应用相关最佳实践并验证结果。
- 提供可执行的步骤和验证方法。
- 需要详细示例时，打开 `resources/implementation-playbook.md`。

## 资源

- `resources/implementation-playbook.md`，包含详细模式和示例。

## 限制
- 仅在任务明确符合此技能范围时使用。
- 不要将输出视为针对特定环境进行验证、测试或专家审查的替代品。
- 如果缺少必需输入、权限、安全边界或成功标准，请停止并请求澄清。
