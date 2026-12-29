---
name: codex-review
description: "针对具体代码变更进行审查，查找可复现缺陷，并准备基于证据的变更日志条目。"
risk: critical
source: community
date_added: "2026-02-27"
license: CC-BY-4.0
license_source: "https://github.com/sickn33/agentic-awesome-skills/blob/87b76a6084fa1f194041f2bf931451a248c8a662/LICENSE-CONTENT"
license_attribution: "Original AAS prose in the revised guide, PR #2843. Earlier material, software and supporting files are outside this declaration."
---

# Codex 代码审查

## 适用时机

审查具体代码变更中的可复现缺陷，并准备基于证据的变更日志条目。

## 工作流程

1. 记录基线版本和目标版本。检查差异、变更涉及的调用点以及适用的仓库说明。如果有获授权的 Codex 审查工具可用，向其提供明确的版本范围，并要求它给出包含路径、影响和复现方法的问题。
2. 使用变更后的代码和具体输入验证每个候选缺陷。优先处理用户可见的回归；除非纯风格问题违反了明确规则，否则不要报告此类问题。
3. 返回包含路径与行号、触发条件、影响和建议修正方式的问题。根据已验证的用户可见行为撰写变更日志条目，并标明未运行的检查。变更日志编辑和对外发布须在用户授权范围内进行。

## 示例

审查一个超时后重试请求的变更。沿写入路径追踪重试逻辑；如果相同输入可能创建重复记录，就报告该缺陷。

## 限制

特定提供方的操作需要相应的已配置工具和授权。报告任何不可用的数据源或操作。

上游项目：https://github.com/BenedictKing/codex-review
