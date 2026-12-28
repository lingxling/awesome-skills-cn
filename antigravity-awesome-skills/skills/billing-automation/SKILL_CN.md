---
name: billing-automation
description: 掌握自动化计费系统，包括循环计费、发票生成、催收管理、按比例分配和税收计算。
risk: safe
source: community
date_added: "2026-02-27"
license: MIT
license_source: "https://github.com/rmyndharis/antigravity-skills/blob/a5dc5cf1a5f148e40374cef5d47e7c3b5575fdcf/LICENSE"
license_attribution: "Adapted for AAS from rmyndharis/antigravity-skills (skills/billing-automation/SKILL.md). The bundled MIT notice includes the updated upstream credits."
---

# 计费自动化

掌握自动化计费系统，包括循环计费、发票生成、催收管理、按比例分配和税收计算。

## 何时使用此技能

- 实现 SaaS 订阅计费
- 自动化发票生成和交付
- 管理失败的支付恢复（催收）
- 计算计划更改的按比例分配费用
- 处理销售税、增值税和商品及服务税
- 处理基于使用情况的计费
- 管理计费周期和续费

## 何时不使用此技能

- 您只需要一次性发票或手动计费
- 任务与计费或订阅无关
- 您无法更改定价、计划或计费流程

## 说明

- 定义计划、定价、计费间隔和按比例分配规则。
- 映射订阅生命周期状态和续费/取消行为。
- 实现发票、付款、重试和催收工作流程。
- 模型每个地区的税收和合规要求。
- 用沙箱支付验证并协调账本输出。
- 如需详细模板，请打开 `resources/implementation-playbook.md`。

## 安全性

- 不要在测试环境中向真实客户收费。
- 在生产部署前验证税收处理和合规义务。

## 资源

- `resources/implementation-playbook.md` - 详细的模式、检查清单和示例。

## 限制

- 仅在任务明确符合上述范围时使用此技能。
- 不要将输出作为特定于环境的验证、测试或专家审查的替代品。
- 如果缺少所需的输入、权限、安全边界或成功标准，请停止并要求澄清。
