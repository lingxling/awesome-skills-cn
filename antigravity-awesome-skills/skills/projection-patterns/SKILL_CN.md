---
name: projection-patterns
description: "从事件流构建读模型和投影。适用于实现 CQRS 读侧、构建物化视图或优化事件溯源系统的查询性能。"
risk: critical
source: community
date_added: "2026-02-27"
license: MIT
license_source: "https://github.com/rmyndharis/antigravity-skills/blob/a5dc5cf1a5f148e40374cef5d47e7c3b5575fdcf/LICENSE"
license_attribution: "Adapted for AAS from rmyndharis/antigravity-skills (skills/projection-patterns/SKILL.md). The bundled MIT notice includes the updated upstream credits."
---

# 投影模式

关于为事件溯源系统构建投影和读模型的综合指南。

## 适用场景

- 构建 CQRS 读模型
- 从事件创建物化视图
- 优化查询性能
- 实现实时仪表板
- 根据事件构建搜索索引
- 汇总多个事件流的数据

## 不适用场景

- 任务与投影模式无关
- 需要处理本技能范围之外的领域或工具

## 指引

- 澄清目标、约束和必需输入。
- 应用相关最佳实践并验证结果。
- 提供可执行的步骤和验证方式。
- 如需详细示例，请打开 `resources/implementation-playbook.md`。

## 资源

- `resources/implementation-playbook.md`：详细模式和示例。

## 限制
- 仅在任务明确符合上述范围时使用此技能。
- 输出不能替代针对具体环境的验证、测试或专家审查。
- 如果缺少必要输入、权限、安全边界或成功标准，请暂停并要求澄清。

## 示例

处理位置为 42 的 `OrderItemAdded` 事件时，在同一事务中应用增量并持久化检查点 42。重放位置 42，验证不会重复增加；在提交前崩溃，验证行更新和检查点会一同回滚。
