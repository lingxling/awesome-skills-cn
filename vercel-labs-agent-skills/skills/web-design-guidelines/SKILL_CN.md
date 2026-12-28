---
name: web-design-guidelines
description: 审查 UI 代码是否符合 Web 界面指南。当被要求"审查我的 UI"、"检查可访问性"、"审计设计"、"审查 UX"或"根据最佳实践检查我的站点"时使用。
metadata:
  author: vercel
  version: "1.1.0"
  argument-hint: <file-or-pattern>
---

# Web 界面指南

审查文件是否符合 Web 界面指南。

## 工作原理

1. 阅读技能自带的指南 [references/command.md](references/command.md)
2. 读取指定的文件（或提示用户输入文件/模式）
3. 根据指南中的所有规则进行检查
4. 以简洁的 `file:line` 格式输出发现

## 指南来源

规则随技能一并提供，位于 [references/command.md](references/command.md)。每次审查前都要阅读该文件。不要从网络获取规则。

此快照固定到指定的上游提交：

来源：https://github.com/vercel-labs/web-interface-guidelines/blob/434b7f91364665f2f733b310ec54809bf8f37937/command.md

SHA-256：`d246b026f4f29b5823a9cc857f9edf3d2507002e055e32040cadeaf3b38e0234`

该文件包含全部规则和输出格式说明。遇到 `$ARGUMENTS` 时，使用用户要求审查的文件或匹配模式。

## 更新指南

将快照更新到较新的上游版本：

1. 获取最新提交 SHA：`gh api repos/vercel-labs/web-interface-guidelines/commits/main --jq .sha`
2. 下载该提交的文件：`curl -fsSL https://raw.githubusercontent.com/vercel-labs/web-interface-guidelines/<SHA>/command.md -o references/command.md`
3. 审查改动，然后更新上方的来源 URL 和 SHA-256（`shasum -a 256 references/command.md`）
4. 重新生成 `skills/web-design-guidelines.zip`，使其与更新后的目录内容一致

## 使用方法

当用户提供文件或模式参数时：
1. 阅读 [references/command.md](references/command.md)
2. 读取指定的文件
3. 应用指南中的所有规则
4. 使用指南中指定的格式输出发现

如果未指定文件，请询问用户要审查哪些文件。
