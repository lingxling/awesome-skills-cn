# Obsidian

Skills for working with Obsidian vaults: Obsidian Markdown, Bases, Canvas, the Obsidian CLI, Obsidian Headless, web pages, and templates.

## Install

In Claude, add [Obsidian from the plugin directory](https://claude.ai/customize/plugins/id/a38fa062-ebd3-48e0-9a0a-1875a6e94ad5%40anthropic-plugin-directory). In Claude Code, run:

```
/plugin install obsidian --marketplace obsidianmd/obsidian-skills
```

In ChatGPT, Codex, or Dots, install [Obsidian from the plugin directory](https://chatgpt.com/plugins/plugins_6aee4fde227881919d61b034b1c31096).

In Antigravity, install [Obsidian from the Antigravity Marketplace](https://antigravity.google/docs/marketplace/?plugin=obsidian#browse-marketplace-plugins) or run `agy plugin install obsidian@antigravity-plugins-partners`.

In Grok Bot, add [Obsidian for Grok Bot](https://x.ai/bot/plugin/88871845).

In Muse, ask it to install the skills from this repository. The `obsidian-cli` skill doesn't work there, because Muse runs in Meta's cloud.

In Cursor, install [Obsidian from the Cursor Marketplace](https://cursor.com/marketplace/obsidian).

In Hermes Agent, install [Obsidian from the Hermes Marketplace](https://hermes-agent.nousresearch.com/marketplace/obsidian) or run `hermes plugins install obsidian`.

In Kiro, run `kiro-cli powers install obsidian`.

In OpenClaw, install [Obsidian from ClawHub](https://clawhub.ai/obsidian/plugins/obsidian) or run `openclaw plugins install @obsidian/obsidian`.

## Requirements

The CLI skill runs the `obsidian` command, which needs the Obsidian desktop app installed, running, and with the CLI turned on. See https://help.obsidian.md/cli for setup. It needs a host that can run local commands, such as Claude Code, Codex, Cursor, or a desktop app session on your computer.

The Markdown, Bases, and Canvas skills only describe file formats, so they also work in chat.

Web extraction uses [Defuddle](https://github.com/kepano/defuddle), which fetches the page you ask for. Template rendering uses [Knap](https://github.com/obsidianmd/knap), which needs Node.js 20 or later. Sync and Publish use [Obsidian Headless](https://help.obsidian.md/headless), which needs Node.js 22 or later and a Sync or Publish subscription, and runs without the desktop app. None of these tools is bundled. When one is missing, the skill asks before installing it from npm.

## Included skills

- obsidian-cli: search, read, create, and manage notes through the running app.
- obsidian-headless: sync and publish vaults from the command line without the app.
- obsidian-markdown: Obsidian links, properties, callouts, and embeds.
- obsidian-bases: Bases files, views, filters, formulas, and summaries.
- json-canvas: Canvas files with nodes, edges, groups, and connections.
- defuddle: extract readable Markdown from public web pages.
- knap: render templates from structured data.

## Scope

This plugin contains skills only, with no MCP server, hooks, or background processes. Using it can bring vault content you ask about into the conversation, and that content is processed by the AI model you use, not only on your computer.

Source: https://github.com/obsidianmd/obsidian-skills
