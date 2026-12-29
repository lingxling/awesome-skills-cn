---
name: dbt-transformation-patterns
description: "适用于 dbt（data build tool）的生产级模式，涵盖模型组织、测试策略、文档和增量处理。"
risk: none
source: community
date_added: "2026-02-27"
license: MIT
license_source: "https://github.com/rmyndharis/antigravity-skills/blob/a5dc5cf1a5f148e40374cef5d47e7c3b5575fdcf/LICENSE"
license_attribution: "Adapted for AAS from rmyndharis/antigravity-skills (skills/dbt-transformation-patterns/SKILL.md). The bundled MIT notice includes the updated upstream credits."
---

# dbt 转换模式

适用于 dbt（data build tool）的生产级模式，涵盖模型组织、测试策略、文档和增量处理。

## 适用时机

- 使用 dbt 构建数据转换流水线
- 将模型组织为 staging、intermediate 和 marts 层
- 实施数据质量测试和文档
- 为大型数据集创建增量模型
- 设置 dbt 项目结构和约定

## 不适用时机

- 项目未使用 dbt 或基于数据仓库的工作流
- 只需要临时 SQL 查询
- 无法访问源数据或架构

## 指令

- 定义模型分层、命名和负责人。
- 实施测试、文档和数据新鲜度检查。
- 选择物化方式和增量策略。
- 使用选择器和 CI 工作流优化运行。
- 需要详细模式时，打开 `resources/implementation-playbook.md`。

## 资源

- `resources/implementation-playbook.md`，包含详细的 dbt 模式和示例。

## 限制
- 仅在任务明确符合上述范围时使用此技能。
- 不要将输出视为针对特定环境进行验证、测试或专家审查的替代品。
- 如果缺少必需输入、权限、安全边界或成功标准，请停止并请求澄清。
