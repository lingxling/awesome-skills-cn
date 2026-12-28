# Skills CLI 中文翻译

[Skills CLI](README.md) 是开放智能体技能生态的命令行工具。你可以在 [skills.sh](https://skills.sh) 查找可复用的智能体指令，也可以阅读[查找与安装技能指南](skills/find-skills/SKILL_CN.md)。

支持 **OpenCode**、**Claude Code**、**Codex**、**Cursor** 以及[另外 74 种智能体](docs/agents.md)。

<p>
  <a href="https://vercel.com/labs#labs-products"><img alt="Vercel Labs Product" src="https://img.shields.io/badge/LABS-PRODUCT-0a0a0a.svg?style=for-the-badge&amp;logo=Vercel&amp;labelColor=000000" height="28"></a>
  <a href="https://www.npmjs.com/package/skills"><img alt="npm version: skills" src="https://img.shields.io/npm/v/skills.svg?style=for-the-badge&amp;labelColor=000000" height="28"></a>
  <a href="https://github.com/vercel-labs/skills/blob/main/LICENSE"><img alt="License: MIT" src="https://img.shields.io/github/license/vercel-labs/skills.svg?style=for-the-badge&amp;labelColor=000000" height="28"></a>
  <a href="https://www.npmjs.com/package/skills"><img alt="npm downloads per month: skills" src="https://img.shields.io/npm/dm/skills.svg?style=for-the-badge&amp;labelColor=000000&amp;label=npm%20downloads" height="28"></a>
  <a href="https://skills.sh/vercel-labs/skills"><img alt="skills.sh" src="https://skills.sh/b/vercel-labs/skills?style=for-the-badge" height="28"></a>
</p>

## 快速开始

需要 Node.js 22.20 或更高版本。默认安装到当前项目，传入 `-g` 即可安装到当前用户的全局环境。

```bash
# 从仓库中交互式选择技能
npx skills add vercel-labs/agent-skills

# 指定技能和智能体
npx skills add vercel-labs/agent-skills --skill web-design-guidelines -a claude-code

# 在 skills.sh 上搜索
npx skills find

# 免安装运行技能，省略 --agent 时只打印提示词
npx skills use vercel-labs/agent-skills@web-design-guidelines --agent claude-code

# 同步 npm 依赖和 package.json 中的技能
npx skills sync -y

# 从 skills-lock.json 恢复项目技能
npx skills install

# 生成新的 SKILL.md 模板
npx skills init my-skill
```

## 命令

| 命令 | 说明 |
| --- | --- |
| [`npx skills add <source>`](docs/commands.md#skills-add) | 从 Git 仓库、网址或本地路径安装技能 |
| [`npx skills find [query]`](docs/commands.md#skills-find) | 搜索技能 |
| [`npx skills install`](docs/commands.md#skills-install) | 从 `skills-lock.json` 恢复技能 |
| [`npx skills sync`](docs/commands.md#skills-sync) | 从 npm 包和 `package.json` 同步技能 |
| [`npx skills list`](docs/commands.md#skills-list) | 列出已安装的技能 |
| [`npx skills use <source>@<skill>`](docs/commands.md#skills-use) | 免安装运行指定技能 |
| [`npx skills check`](docs/commands.md#skills-check) | 检查可用更新和本地改动 |
| [`npx skills update [skills...]`](docs/commands.md#skills-update) | 更新已安装的技能 |
| [`npx skills remove [skills...]`](docs/commands.md#skills-remove) | 移除已安装的技能 |
| [`npx skills init [name]`](docs/commands.md#skills-init) | 创建 `SKILL.md` 模板 |
| [`npx skills config`](docs/commands.md#skills-config) | 查看、编辑和校验 YAML 配置 |

执行 `npx skills --help` 或查看 [CLI 参考手册](docs/commands.md)，了解所有选项和来源格式。

## 锁文件中的内容哈希

第 2 版 `skills-lock.json` 为每个项目技能保存一个 `computedHash`，由安装在 `.agents/skills/<name>` 下的文件计算得出。`list`、`check` 和 `install --frozen-lockfile` 会将其与磁盘内容进行比较。外部工具可按以下步骤复现结果。

1. 收集技能目录中的全部文件，跳过 `metadata.json`、`.git`、`__pycache__` 和 `__pypackages__`。跟随指向文件或文件夹的符号链接，跳过失效链接、循环链接、指向 `.git` 的链接以及超出允许范围的链接。对于 `github`、`gitlab` 和 `git` 来源，范围为仓库根目录。对于本地路径，范围为技能目录。
2. 将文件路径统一为相对技能目录的路径，用 `/` 分隔。
3. 对不含 NUL 字节的文本文件，将 CRLF 换成 LF。保留二进制文件原样。
4. 按路径的原始 UTF-8 字节排序，不采用本地化排序。
5. 对每个文件，依次将路径、NUL、用十进制 ASCII 表示的第 3 步处理后的字节数、NUL 和文件内容输入同一个 SHA-256 摘要计算过程。
6. 用小写十六进制表示摘要。

测试向量如下。

| 文件 | `computedHash` |
| --- | --- |
| 无文件 | `e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855` |
| `SKILL.md` = `# hi\n` | `93c36952d8843b33e68ae970ebabcc03e1687c9bb0dd1ecaf357060318952f55` |
| `SKILL.md` = `a\n`, `docs/b.md` = `b\n` | `b22c4d22aa319d2924312fa18fcbfedc88fa89c74dbd8f298c683e1caf7b7f24` |

最后一个向量等价于 `printf 'SKILL.md\0002\000a\ndocs/b.md\0002\000b\n' | sha256sum`.

Git 条目还会保存 `commit`。无论是否指定 `--frozen-lockfile`，`skills install` 都会拉取锁定的提交。`skills sync --frozen-lockfile` 也会这样做。即使 `ref` 的最新提交已变化，`computedHash` 仍保持稳定。`skills update` 会更新 `commit` 并为旧条目补齐该字段。Git 托管服务需要支持按 SHA 拉取提交，GitHub 和 GitLab 均支持。

使用 `--rename` 时，哈希针对安装后的副本计算。由于 `SKILL.md` 的元数据中保存了新的 `name`，结果会与上游不同。

读取 v1 锁文件时，工具会离线升级。若已安装技能与 v1 哈希匹配，就计算 v2 哈希。其余条目的哈希留空，直到 `skills install` 重新获取它们。在此之前，使用 `--frozen-lockfile` 会失败。

## 文档

- [CLI 参考手册](docs/commands.md)涵盖来源格式、选项、同步、恢复与配置。
- [支持的智能体](docs/agents.md)列出了智能体 ID、技能目录与功能对照表。
- [创建技能](docs/creating-skills.md)介绍 `SKILL.md` 元数据、发现路径与插件清单。
- [故障排查与配置](docs/troubleshooting.md)介绍常见修复方法、环境变量、子模块与遥测。
- [编程接口](docs/api.md)介绍库入口 `import { installSkills } from 'skills'`。

## 遥测

`skills` 会发送匿名使用数据。设置 `DISABLE_TELEMETRY=1` 或 `DO_NOT_TRACK=1` 可停用遥测与安全审计请求，详见[遥测说明](docs/troubleshooting.md#telemetry)。

## 相关链接

- [技能目录](https://skills.sh)
- [智能体技能规范](https://agentskills.io)
- [Vercel 智能体技能](https://github.com/vercel-labs/agent-skills)

## 许可证

[MIT 许可证](LICENSE)。
