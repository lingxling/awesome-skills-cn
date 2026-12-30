---
name: github
description: "使用 `gh` 命令行工具管理议题和拉取请求、查看 Actions 运行记录并查询 GitHub API。"
risk: safe
source: "Dimillian/Skills (MIT)"
date_added: "2026-03-25"
license: MIT
license_source: "https://github.com/dimillian/skills/blob/05ba982bfeb0d77d3c97d4542b0ee15034d05f84/LICENSE"
license_attribution: "Adapted from dimillian/skills for AAS. See LICENSE for the upstream notice."
---

# GitHub 技能

通过 `gh` 命令行工具操作 GitHub。如果当前目录不在 Git 仓库中，务必指定 `--repo owner/repo`，也可直接使用 URL。

## 适用场景
- 用户询问 GitHub 议题、拉取请求、工作流运行记录或 CI 失败原因。
- 需要在命令行使用 `gh issue`、`gh pr`、`gh run` 或 `gh api`。

## 拉取请求

检查拉取请求的 CI 状态。
```bash
gh pr checks 55 --repo owner/repo
```

列出最近的工作流运行记录。
```bash
gh run list --repo owner/repo --limit 10
```

查看指定运行记录，找出失败的步骤。
```bash
gh run view <run-id> --repo owner/repo
```

只查看失败步骤的日志。
```bash
gh run view <run-id> --repo owner/repo --log-failed
```

### 排查 CI 失败原因

按以下顺序排查失败的 CI 任务。

1. **检查拉取请求状态**，确定哪些检查未通过。
   ```bash
   gh pr checks 55 --repo owner/repo
   ```
2. **列出最近的运行记录**，找到相关的运行 ID。
   ```bash
   gh run list --repo owner/repo --limit 10
   ```
3. **查看失败的运行记录**，确定哪些作业和步骤失败。
   ```bash
   gh run view <run-id> --repo owner/repo
   ```
4. **获取失败日志**，查看失败步骤的详细输出。
   ```bash
   gh run view <run-id> --repo owner/repo --log-failed
   ```

## 使用 API 进行高级查询

如果其他子命令无法提供所需数据，可以使用 `gh api` 命令查询。

获取拉取请求的指定字段。
```bash
gh api repos/owner/repo/pulls/55 --jq '.title, .state, .user.login'
```

## JSON 输出

大多数命令支持通过 `--json` 输出结构化数据。可使用 `--jq` 筛选结果。

```bash
gh issue list --repo owner/repo --json number,title --jq '.[] | "\(.number): \(.title)"'
```

## 限制
- 仅在任务明确符合上述范围时使用此技能。
- 输出不能替代针对具体环境的验证、测试或专家审查。
- 如果缺少必要的输入、权限、安全边界或成功标准，请暂停并要求澄清。
