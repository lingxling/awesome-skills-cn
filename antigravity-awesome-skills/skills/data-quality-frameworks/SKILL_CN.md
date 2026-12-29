---
name: data-quality-frameworks
description: "使用 Great Expectations、dbt 测试和数据契约实现数据质量验证。适用于构建数据质量流水线、实施验证规则或建立数据契约。"
risk: critical
source: community
date_added: "2026-02-27"
license: MIT
license_source: "https://github.com/rmyndharis/antigravity-skills/blob/a5dc5cf1a5f148e40374cef5d47e7c3b5575fdcf/LICENSE"
license_attribution: "Adapted for AAS from rmyndharis/antigravity-skills (skills/data-quality-frameworks/SKILL.md). The bundled MIT notice includes the updated upstream credits."
---

# 数据质量框架

介绍使用 Great Expectations、dbt 测试和数据契约实现数据质量的生产模式，以确保数据流水线可靠。

## 适用时机

- 在流水线中实施数据质量检查
- 设置 Great Expectations 验证
- 构建全面的 dbt 测试套件
- 在团队之间建立数据契约
- 监控数据质量指标
- 在 CI/CD 中自动执行数据验证

## 不适用时机

- 数据源尚未定义或不可用
- 你无法修改验证规则或架构
- 任务与数据质量或契约无关

## 指令

- 确定关键数据集和质量维度。
- 定义预期、测试和契约规则。
- 在 CI/CD 中自动执行验证并安排检查。
- 设置告警、负责人和补救步骤。
- 需要详细模式时，打开 `resources/implementation-playbook.md`。

## 安全

- 没有回退方案时，避免阻断关键流水线。
- 妥善保护验证输出中的敏感数据。

## 资源

- `resources/implementation-playbook.md`，包含详细框架、模板和示例。

## 限制
- 仅在任务明确符合上述范围时使用此技能。
- 不要将输出视为针对特定环境进行验证、测试或专家审查的替代品。
- 如果缺少必需输入、权限、安全边界或成功标准，请停止并请求澄清。
