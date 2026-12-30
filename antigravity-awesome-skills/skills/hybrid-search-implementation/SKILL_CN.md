---
name: hybrid-search-implementation
description: "结合向量检索和关键词检索来改善检索效果。适用于实现 RAG 系统、构建搜索引擎，或单独使用任一方法都无法达到所需召回率的场景。"
risk: safe
source: community
date_added: "2026-02-27"
license: MIT
license_source: "https://github.com/rmyndharis/antigravity-skills/blob/a5dc5cf1a5f148e40374cef5d47e7c3b5575fdcf/LICENSE"
license_attribution: "Adapted for AAS from rmyndharis/antigravity-skills (skills/hybrid-search-implementation/SKILL.md). The bundled MIT notice includes the updated upstream credits."
---

# 混合检索实现

介绍结合向量相似度检索和关键词检索的常用模式。

## 适用场景

- 构建召回率更高的 RAG 系统
- 结合语义理解和精确匹配
- 处理包含名称、代码等特定词项的查询
- 改善专业领域词汇的检索效果
- 解决纯向量检索遗漏关键词匹配结果的问题

## 不适用场景

- 任务与混合检索的实现无关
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
