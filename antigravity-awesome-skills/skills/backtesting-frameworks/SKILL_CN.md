---
name: backtesting-frameworks
description: 构建稳健的、生产级的回测系统，避免常见陷阱并产生可靠的策略性能估计。
risk: safe
source: community
date_added: "2026-02-27"
license: MIT
license_source: "https://github.com/rmyndharis/antigravity-skills/blob/a5dc5cf1a5f148e40374cef5d47e7c3b5575fdcf/LICENSE"
license_attribution: "Adapted for AAS from rmyndharis/antigravity-skills (skills/backtesting-frameworks/SKILL.md). The bundled MIT notice includes the updated upstream credits."
---

# 回测框架

构建稳健的、生产级的回测系统，避免常见陷阱并产生可靠的策略性能估计。

## 何时使用此技能

- 开发交易策略回测
- 构建回测基础设施
- 验证策略性能和稳健性
- 避免常见的回测偏差
- 实现前向走测试

## 何时不使用此技能

- 您需要实时交易执行或投资建议
- 历史数据质量不确定或不完整
- 任务仅是快速性能总结

## 说明

- 定义假设、样本集、时间框架和评估标准。
- 构建时点数据管道和现实成本模型。
- 实现事件驱动的模拟和执行逻辑。
- 使用训练/验证/测试分割和前向走测试。
- 如需详细示例，请打开 `resources/implementation-playbook.md`。

## 安全性

- 不要将回测作为未来性能的保证。
- 避免提供财务或投资建议。

## 资源

- `resources/implementation-playbook.md` - 详细的模式和示例。

## 限制

- 仅在任务明确符合上述范围时使用此技能。
- 不要将输出作为特定于环境的验证、测试或专家审查的替代品。
- 如果缺少所需的输入、权限、安全边界或成功标准，请停止并要求澄清。
