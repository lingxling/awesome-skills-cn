---
name: resolving-merge-conflicts
description: "解决正在进行的 Git 合并或变基操作中的冲突。"
risk: critical
source: https://github.com/mattpocock/skills/tree/main/skills/engineering/resolving-merge-conflicts
source_repo: mattpocock/skills
source_type: community
date_added: 2026-07-01
license: MIT
license_source: https://github.com/mattpocock/skills/blob/main/LICENSE
---

## 适用场景

需要解决正在进行的 Git 合并或变基操作中的冲突时使用。

1. **查看合并或变基的当前状态。** 检查 Git 历史和存在冲突的文件。

2. **查找每处冲突的原始依据。** 深入了解每项改动的原因和最初意图。阅读提交说明，查看拉取请求、原始议题或工单。

3. **逐块解决冲突。** 尽可能兼顾双方意图。若两者不兼容，选择符合既定合并目标的方案并记录取舍。**不要**擅自引入新行为。如果现有证据不足以协调双方意图，保留冲突状态，并说明尚待决定的问题。如果用户要求中止，先确认中止后会恢复哪些内容，再按要求操作。

4. 找出并运行项目的**自动化检查**。通常先做类型检查，再运行测试，最后执行格式化。修复合并导致的问题。

5. **完成合并或变基。** 只暂存已审查的冲突解决结果，检查暂存差异中有无无关工作，并在授权范围内依照仓库规则提交。若正在变基，继续执行变基流程，直到所有提交都已处理完毕。

## 示例

**用户请求**

> 请使用 @resolving-merge-conflicts 解决当前 Git 合并或变基中的冲突。

## 限制

- 仅在任务明确符合上游技能的用途和本地项目背景时使用。
- 应用变更前，核实命令、生成的代码、依赖项、凭据和外部服务的行为。
- 示例不能替代针对具体环境的测试、安全审查，也不能代替用户对破坏性操作或产生费用的操作的授权。
