---
name: attack-tree-construction
description: "构建全面的攻击树以可视化威胁路径。在绘制攻击场景、识别防御缺口或与利益相关者沟通安全风险时使用。"
risk: offensive
source: community
date_added: "2026-02-27"
license: MIT
license_source: "https://github.com/rmyndharis/antigravity-skills/blob/a5dc5cf1a5f148e40374cef5d47e7c3b5575fdcf/LICENSE"
license_attribution: "Adapted for AAS from rmyndharis/antigravity-skills (skills/attack-tree-construction/SKILL.md). The bundled MIT notice includes the updated upstream credits."
---

> **⚠️ 仅授权使用**
> 此技能仅用于教育目的或授权的安全评估。
> 在使用此工具前，你必须获得系统所有者的明确书面许可。
> 滥用此工具是违法的，严格禁止。

> **强制确认门**
> 在运行任何探测、利用、改变、持续、从目标提取数据或尝试凭证访问的命令前：
> 1. 要求用户说明确切的目标 URL、IP、帐户或资源。
> 2. 要求用户确认书面授权和允许的范围。
> 3. 显示确切的命令并解释其预期效果。
> 4. 在当前对话中等待明确确认。
>
> 没有该确认，保持只读并仅提供防御指导。优选沙箱、一次性 VM 或受控实验室。

> 仅授权使用：仅将此技能用于授权的安全评估、防御验证或受控教育环境。

# 攻击树构造

系统的攻击路径可视化和分析。

## 何时使用此技能

- 可视化复杂的攻击场景
- 识别防御缺口和优先级
- 与利益相关者沟通风险
- 规划防御投资或测试范围

## 何时不使用此技能

- 你缺乏建模系统的授权或定义范围
- 任务是常规风险审查而不是攻击路径建模
- 请求与安全评估或设计无关

## 说明

- 确认范围、资产和根节点的攻击者目标。
- 使用 AND/OR 结构分解为子目标。
- 用成本、技能、时间和可检测性为叶子标注。
- 为每个分支映射缓解措施并优先考虑高影响路径。
- 如果需要详细模板，打开 `resources/implementation-playbook.md`。

## 安全

- 仅与授权的利益相关者共享攻击树。
- 除非需要，否则避免包含敏感的利用细节。

## 资源

- `resources/implementation-playbook.md` 用于详细的模式、模板和示例。

## 限制

- 仅当任务明确匹配上述范围时才使用此技能。
- 不要将输出视为环境特定验证、测试或专家审查的替代品。
- 如果缺少必需的输入、权限、安全边界或成功标准，请停止并要求澄清。
