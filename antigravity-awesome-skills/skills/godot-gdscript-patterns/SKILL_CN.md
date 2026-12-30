---
name: godot-gdscript-patterns
description: "掌握 Godot 4 中的 GDScript 开发模式，包括信号、场景、状态机和性能优化。适用于开发 Godot 游戏、实现游戏系统或学习 GDScript 最佳实践。"
risk: safe
source: community
date_added: "2026-02-27"
license: MIT
license_source: "https://github.com/rmyndharis/antigravity-skills/blob/a5dc5cf1a5f148e40374cef5d47e7c3b5575fdcf/LICENSE"
license_attribution: "Adapted for AAS from rmyndharis/antigravity-skills (skills/godot-gdscript-patterns/SKILL.md). The bundled MIT notice includes the updated upstream credits."
---

# Godot GDScript 开发模式

介绍在 Godot 4.x 中使用 GDScript 开发游戏的实用模式，涵盖架构、信号、场景和优化。

## 适用场景

- 使用 Godot 4 开发游戏
- 用 GDScript 实现游戏系统
- 设计场景架构
- 管理游戏状态
- 优化 GDScript 性能
- 学习 Godot 最佳实践

## 不适用场景

- 任务与 Godot GDScript 开发模式无关
- 需要使用超出本技能范围的专业知识或工具

## 操作步骤

- 明确目标、约束条件和必要的输入。
- 应用相关的最佳实践并验证结果。
- 给出可执行的步骤和验证方法。
- 需要详细示例时，打开 `resources/implementation-playbook.md`。

## 资源

- `resources/implementation-playbook.md` 提供详细的模式说明和示例。

## 限制
- 仅在任务明确符合上述范围时使用此技能。
- 输出不能替代针对具体环境的验证、测试或专家审查。
- 如果缺少必要的输入、权限、安全边界或成功标准，请暂停并要求澄清。

操作手册中的示例是分属不同文件的片段。使用前需补齐输入映射中的动作、场景节点、Player 和 State 子类、`die()` 以及项目特有的辅助函数。对象池要求场景根节点与 CanvasItem 兼容，并显式重置物理和碰撞状态。停用处理和隐藏对象无法阻止所有信号回调，因此非活动对象必须忽略命中事件。检查初始状态，防止异步加载或切换场景时产生重复请求。存档时须校验数据模式、版本和取值范围，并以原子操作替换文件。发行版游戏中的硬编码加密密钥可以被提取，不能用来保护机密或作为反作弊的信任基础。检查保存、打开和删除失败的情况。固定 Godot 版本并使用性能分析器测量，再判断性能是否提升。参见 [Godot 暂停与处理模式](https://docs.godotengine.org/en/stable/tutorials/scripting/pausing_games.html)。
