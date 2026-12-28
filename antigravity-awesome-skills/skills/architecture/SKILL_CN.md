---
name: architecture
description: "架构决策框架。需求分析、权衡评估、ADR 文档。当做出架构决策或分析系统设计时使用。"
risk: safe
source: community
date_added: "2026-02-27"
license: MIT
license_source: "https://github.com/vudovn/ag-kit/blob/d64d2fcf56908aaf76ed86e124c7616397ea72f5/LICENSE"
license_attribution: "Adapted for AAS from vudovn/ag-kit (.agent/skills/architecture/SKILL.md)."
---

# 架构决策框架

> "需求驱动架构。权衡告知决策。ADR 捕捉基本原理。"

## 🎯 选择性阅读规则

**仅读取与请求相关的文件！** 检查内容地图，找到你需要的内容。

| 文件 | 说明 | 何时阅读 |
|------|-------------|--------------|
| `context-discovery.md` | 要问的问题、项目分类 | 开始架构设计 |
| `trade-off-analysis.md` | ADR 模板、权衡框架 | 记录决策 |
| `pattern-selection.md` | 决策树、反模式 | 选择模式 |
| `examples.md` | MVP、SaaS、企业示例 | 参考实现 |
| `patterns-reference.md` | 快速查找模式 | 模式比较 |

---

## 🔗 相关技能

| 技能 | 用于 |
|-------|---------|
| `@[skills/database-design]` | 数据库架构设计 |
| `@[skills/api-patterns]` | API 设计模式 |
| `@[skills/deployment-procedures]` | 部署架构 |

---

## 核心原则

**"简洁是终极的精妙。"**

- 从简单开始
- 仅在经过证明必要时才增加复杂性
- 你总是可以稍后添加模式
- 删除复杂性比添加要困难得多

---

## 验证清单

在最终确定架构之前：

- [ ] 需求清楚理解
- [ ] 约束已识别
- [ ] 每个决策都有权衡分析
- [ ] 已考虑更简单的替代方案
- [ ] 为重要决策编写了 ADR
- [ ] 团队专长与选择的模式相匹配

## 何时使用

此技能适用于执行概述中描述的工作流或操作。

## 限制

- 仅当任务明确匹配上述范围时才使用此技能。
- 不要将输出视为环境特定验证、测试或专家审查的替代品。
- 如果缺少必需的输入、权限、安全边界或成功标准，请停止并要求澄清。
