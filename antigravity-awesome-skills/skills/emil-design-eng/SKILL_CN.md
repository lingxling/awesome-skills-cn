---
name: emil-design-eng
description: "参考 Emil Kowalski 关于动画、交互反馈、组件细节和无障碍设计的指南，设计和审查精致的用户界面。"
category: frontend
risk: critical
source: community
source_repo: emilkowalski/skills
source_type: community
date_added: "2026-06-25"
author: Emil Kowalski
license: MIT
license_source: https://github.com/emilkowalski/skills/blob/a81dbca07f2217b7103e510c0f13f8d5b017afc9/LICENSE
---

# 设计工程

## 详细指南

应用本技能前，请阅读[完整的设计工程指南](references/detailed-guide.md)。其中包含固定版本的上游操作流程和 AAS 的安全边界。执行完整流程时请通读指南，处理专项需求时可按需阅读相关章节。

## 适用场景

用户要求打磨界面、改进交互反馈和组件细节，或审查与实现动效时使用。

## 示例

用户可能会说“请优化这个设置面板的交互反馈和过渡效果”。此时应检查项目的设计令牌，遵循详细指南，只实现用户要求的改动，并验证键盘操作和减少动态效果设置下的表现。这里只演示流程，未提供实测结果。

## 限制与安全要求

项目要求和无障碍需求优先于个人偏好的默认做法。为手势操作提供键盘替代方式，确保装饰性的重复元素不会获得焦点，核实已安装版本的 API，并将编辑和依赖安装限制在获准的任务范围内。仍需在设备上检查实际渲染效果与交互行为。

## 来源

作者为 Emil Kowalski，采用 MIT 许可证，详见 LICENSE。引自 `emilkowalski/skills` 的 `a81dbca07f2217b7103e510c0f13f8d5b017afc9` 版本，详细指南中保留了完整的署名和操作流程。
