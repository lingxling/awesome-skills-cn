---
name: conductor-manage
description: "管理轨道生命周期：存档、恢复、删除、重命名和清理"
risk: critical
source: community
date_added: "2026-02-27"
license: MIT
license_source: "https://github.com/rmyndharis/antigravity-skills/blob/a5dc5cf1a5f148e40374cef5d47e7c3b5575fdcf/LICENSE"
license_attribution: "Adapted for AAS from rmyndharis/antigravity-skills (skills/conductor-manage/SKILL.md). The bundled MIT notice includes the updated upstream credits."
---

# 轨道管理器

管理完整的轨道生命周期，包括存档、恢复、删除、重命名和清理孤立的工件。

## 使用此技能的场景

- 存档、恢复、重命名或删除 Conductor 轨道
- 列出轨道状态或清理孤立的工件
- 在活跃、已完成和已存档状态之间管理轨道生命周期

## 不使用此技能的场景

- Conductor 未在存储库中初始化
- 您没有权限修改轨道元数据或文件
- 任务与 Conductor 轨道管理无关

## 说明

- 在继续之前验证 `conductor/` 结构和所需文件。
- 从参数或交互式提示确定操作模式。
- 在应用之前确认破坏性操作（删除/清理）。
- 一致地更新 `tracks.md` 和元数据。
- 如果需要详细步骤，打开 `resources/implementation-playbook.md`。

## 安全性

- 在删除操作之前备份轨道数据。
- 避免在没有明确批准的情况下移除已存档的轨道。

## 资源

- `resources/implementation-playbook.md` 用于详细模式、提示和工作流程。

## 限制
- 仅在任务清楚地符合上述范围时使用此技能。
- 不要将输出作为环境特定验证、测试或专家审查的替代品。
- 如果缺少必需的输入、权限、安全边界或成功标准，请停止并寻求澄清。
