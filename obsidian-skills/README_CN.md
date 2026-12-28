# Obsidian Skills 中文翻译版

> 本项目是 [Obsidian Skills](https://github.com/obsidianmd/obsidian-skills) 的中文翻译版本，隶属于 [awesome-skills-cn](https://github.com/lxl666666/awesome-skills-cn)。技能遵循 [Agent Skills 规范](https://agentskills.io/specification)，可用于支持该规范的各类代理。
>
> 翻译说明：技能名称、命令、代码块、URL 和文件路径保留英文，以确保技术准确性。

---

供 Obsidian 使用的 Agent Skills。

## 安装

Obsidian 是 Claude、ChatGPT、Dots、Antigravity、Cursor、Grok Bot、Hermes、Kiro 和 OpenClaw 的官方插件。其他代理通常可从 GitHub 安装技能。

### Claude

从[官方 Claude 插件目录](https://claude.ai/customize/plugins/id/a38fa062-ebd3-48e0-9a0a-1875a6e94ad5%40anthropic-plugin-directory)添加 Obsidian。Claude Code CLI 可运行：

```sh
claude plugin marketplace add obsidianmd/obsidian-skills
claude plugin install obsidian@obsidian-skills
```

在 Claude Code 会话中也可运行：

```sh
/plugin marketplace add obsidianmd/obsidian-skills
/plugin install obsidian@obsidian-skills
```

之后运行 `claude plugin update obsidian@obsidian-skills` 获取新技能。

### ChatGPT

从 [ChatGPT 插件目录](https://chatgpt.com/plugins/plugins_6aee4fde227881919d61b034b1c31096)添加 Obsidian。插件适用于 ChatGPT、Codex 和 Dots。

也可从此仓库安装：

```sh
codex plugin marketplace add obsidianmd/obsidian-skills
```

然后在 Codex 或 ChatGPT 桌面应用的插件目录中安装 Obsidian。

### Antigravity

从 [Antigravity Marketplace](https://antigravity.google/docs/marketplace/?plugin=obsidian#browse-marketplace-plugins)安装，或运行：

```sh
agy plugin install obsidian@antigravity-plugins-partners
```

### Grok Bot

打开 [Obsidian for Grok Bot](https://x.ai/bot/plugin/88871845)，选择 **Add to Grok Bot**。

### Muse

请 Muse 从 https://github.com/obsidianmd/obsidian-skills 安装技能。Muse 在 Meta 云端运行，因此 `obsidian-cli` 技能无法在那里使用。如果在 Muse 中使用 Obsidian Headless，需在 Meta 云端登录并同步仓库。

### Cursor

从 [Cursor Marketplace](https://cursor.com/marketplace/obsidian)安装 Obsidian。

### Hermes Agent

从 [Hermes Marketplace](https://hermes-agent.nousresearch.com/marketplace/obsidian)安装，或运行：

```sh
hermes plugins install obsidian
```

### Kiro

```sh
kiro-cli powers install obsidian
```

### OpenClaw

通过 OpenClaw CLI 从 [ClawHub](https://clawhub.ai/obsidian/plugins/obsidian)安装：

```sh
openclaw plugins install @obsidian/obsidian
```

### GitHub Copilot、OpenCode 和其他代理

使用 [npx skills](https://github.com/vercel-labs/skills)安装，工具会询问要安装到哪些代理：

```sh
npx skills add https://github.com/obsidianmd/obsidian-skills
```

手动安装时，将 `plugins/obsidian/skills/` 中的文件夹复制到代理的技能目录，例如 GitHub Copilot 的 `~/.copilot/skills/`。

## 发布维护

使用以下命令更新每个清单中的插件版本：

```sh
./scripts/bump.sh patch
```

脚本也接受 `major`、`minor` 或明确版本号（如 `1.1.0`）。

Gemini CLI 从最新 GitHub release 安装，因此每个版本都需发布对应版本号的 release。`Gemini release archive` 工作流会附上包含技能实际副本的 `obsidian-gemini.tar.gz`。不要在 release 中附加其他文件：如果附件不止一个，Gemini CLI 只会在恰有一个文件时选取它；否则会回退到不含 Gemini manifest 的源代码归档。可在本地运行 `./scripts/package-gemini.sh` 构建归档。

发布 GitHub release 时，`ClawHub release` 工作流会把带标签的插件发布到 ClawHub。要发布已有 release，可手动运行工作流并输入对应标签。

## 技能

| 技能 | 描述 |
|---|---|
| [obsidian-markdown](plugins/obsidian/skills/obsidian-markdown) | 创建和编辑 [Obsidian Flavored Markdown](https://help.obsidian.md/obsidian-flavored-markdown)（`.md`），支持维基链接、嵌入、标注、属性和 Obsidian 专属语法 |
| [obsidian-bases](plugins/obsidian/skills/obsidian-bases) | 创建和编辑 [Obsidian Bases](https://help.obsidian.md/bases/syntax)（`.base`），支持视图、筛选器、公式和摘要 |
| [json-canvas](plugins/obsidian/skills/json-canvas) | 创建和编辑 [JSON Canvas](https://jsoncanvas.org/)（`.canvas`），支持节点、边、组和连接 |
| [obsidian-cli](plugins/obsidian/skills/obsidian-cli) | 通过 [Obsidian CLI](https://help.obsidian.md/cli) 操作仓库，包括插件和主题开发 |
| [obsidian-headless](plugins/obsidian/skills/obsidian-headless) | 通过 [Obsidian Headless](https://help.obsidian.md/headless) 从命令行同步和发布仓库，无需桌面应用 |
| [defuddle](plugins/obsidian/skills/defuddle) | 使用 [Defuddle](https://github.com/kepano/defuddle) 从网页提取易读 Markdown，去除杂项内容以节省 token |
| [knap](plugins/obsidian/skills/knap) | 使用 [Knap](https://github.com/obsidianmd/knap) 基于 JSON 或 CSV 数据渲染 Markdown 模板，支持批量生成文件 |
