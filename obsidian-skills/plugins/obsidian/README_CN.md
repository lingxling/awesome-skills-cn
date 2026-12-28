# Obsidian

用于处理 Obsidian 仓库的技能：Obsidian Markdown、Bases、Canvas、Obsidian CLI、Obsidian Headless、网页提取和模板。

## 安装

在 Claude 中，从[插件目录](https://claude.ai/customize/plugins/id/a38fa062-ebd3-48e0-9a0a-1875a6e94ad5%40anthropic-plugin-directory)添加 Obsidian。在 Claude Code 中运行：

```sh
/plugin install obsidian --marketplace obsidianmd/obsidian-skills
```

在 ChatGPT、Codex 或 Dots 中，从 [ChatGPT 插件目录](https://chatgpt.com/plugins/plugins_6aee4fde227881919d61b034b1c31096)安装 Obsidian。

在 Antigravity 中，从 [Antigravity Marketplace](https://antigravity.google/docs/marketplace/?plugin=obsidian#browse-marketplace-plugins)安装，或运行 `agy plugin install obsidian@antigravity-plugins-partners`。

在 Grok Bot 中添加 [Obsidian for Grok Bot](https://x.ai/bot/plugin/88871845)。

在 Muse 中，请它从此仓库安装技能。Muse 在 Meta 云端运行，因此 `obsidian-cli` 技能无法使用。

在 Cursor 中，从 [Cursor Marketplace](https://cursor.com/marketplace/obsidian)安装 Obsidian。

在 Hermes Agent 中，从 [Hermes Marketplace](https://hermes-agent.nousresearch.com/marketplace/obsidian)安装，或运行 `hermes plugins install obsidian`。

在 Kiro 中运行 `kiro-cli powers install obsidian`。

在 OpenClaw 中，从 [ClawHub](https://clawhub.ai/obsidian/plugins/obsidian)安装，或运行 `openclaw plugins install @obsidian/obsidian`。

## 要求

CLI 技能使用 `obsidian` 命令，需要安装并运行 Obsidian 桌面应用，并启用 CLI。设置说明见 https://help.obsidian.md/cli。运行环境需要能够执行本地命令，例如 Claude Code、Codex、Cursor 或电脑上的桌面应用会话。

Markdown、Bases 和 Canvas 技能只说明文件格式，因此也可在聊天中使用。

网页提取使用 [Defuddle](https://github.com/kepano/defuddle)，会抓取用户指定的网页。模板渲染使用 [Knap](https://github.com/obsidianmd/knap)，需要 Node.js 20 或更高版本。同步和发布使用 [Obsidian Headless](https://help.obsidian.md/headless)，需要 Node.js 22 或更高版本以及 Sync 或 Publish 订阅，并且无需桌面应用。这些工具都未随插件打包；缺少工具时，技能会先询问，再从 npm 安装。

## 包含的技能

- obsidian-cli：通过运行中的应用搜索、读取、创建和管理笔记。
- obsidian-headless：无需应用，从命令行同步和发布仓库。
- obsidian-markdown：Obsidian 链接、属性、标注和嵌入。
- obsidian-bases：Bases 文件、视图、筛选器、公式。
- json-canvas：含节点、边、组和连接的 Canvas 文件。
- defuddle：从公开网页提取可读 Markdown。
- knap：根据结构化数据渲染模板。

## 范围

此插件只包含技能，不含 MCP 服务器、钩子或后台进程。使用它可能会将用户询问的仓库内容带入对话；这些内容由所用 AI 模型处理，并非只在本机处理。

来源：https://github.com/obsidianmd/obsidian-skills
