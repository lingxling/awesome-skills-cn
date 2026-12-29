---
name: "design-how-token-mapping"
description: "以只读方式将硬编码的样式值映射到语义化设计令牌，标明精确匹配、近似匹配、存在歧义和无匹配项的情况。"
category: "design"
risk: "safe"
source: "https://github.com/arla6ka/design.how/tree/1ce5304466db2ba47a7a7524603e86df77c702bd/skills/token-mapping"
source_repo: "arla6ka/design.how"
source_type: "community"
license: "MIT"
license_source: "https://github.com/arla6ka/design.how/blob/1ce5304466db2ba47a7a7524603e86df77c702bd/LICENSE"
author: "Arlan Marat"
date_added: "2026-11-19"
---

# 将样式值映射到设计令牌

## 适用场景

需要审核页面、文件或代码变更中的设计令牌时使用。要落实修改，请使用 `design-how-build-design-system`。

## 工作流程

1. 找出项目实际使用的令牌定义，解析别名和主题覆盖规则。记录每个字面量对应的属性、状态、上下文、单位和出现频次。如果仅凭样式声明无法解释渲染结果，请查看计算样式。
2. 先按语义角色匹配，再比较解析后的值。优先选择在所有适用主题下都精确匹配的令牌。颜色相同但语义角色不兼容时，标记为有歧义。对于近似匹配，报告实测差值及其单位。条件允许时，统一使用基于人眼感知的色差指标。
3. 将每条记录归为精确匹配、近似匹配、有歧义、无对应令牌或有意保留的例外。列出源代码位置、原始值、候选令牌及取舍。标出可能改变对比度的文字和背景组合。如果没有对应令牌，建议一个语义角色名称，保持令牌注册表不变。

## 示例

在浅色模式下，危险警报中的 `#ad2139` 同时匹配 `--badge-brand` 和 `--text-danger`。检查深色模式的表现，优先为警报文字选择表示危险的令牌，并记录未采用的候选项。

## 限制

本技能只生成报告。请勿编辑文件或创建令牌。缺失主题或无法解析计算样式都会降低结论的可信度，必须在报告中注明。

## 随附资源

遵循随附的[映射规则](references/mapping-rules.md)。如果已安装同级技能 `design-how-build-design-system`，请参考其中的术语表。

## 来源

改编自 Arlan Marat 的 [design.how](https://github.com/arla6ka/design.how/tree/1ce5304466db2ba47a7a7524603e86df77c702bd/skills/token-mapping)。参见 [MIT 许可证](LICENSE)。
