# Awesome OpenClaw Skills 中文翻译

> 本文档是 [Awesome OpenClaw Skills](https://github.com/VoltAgent/awesome-clawdbot-skills) 项目的中文翻译版本。

## 关于本翻译

### 翻译项目介绍

本翻译属于 [awesome-skills-cn](https://github.com/lingxling/awesome-skills-cn) 项目的一部分，致力于将优秀的英文 SKILL 翻译成中文。本翻译涵盖了 OpenClaw 生态系统中的技能集合，帮助中文用户更好地了解和使用这些技能。

### 原项目介绍

**Awesome OpenClaw Skills** 是一个收集和整理 OpenClaw 社区构建的技能的项目。OpenClaw 是一个在本地运行的 AI 助手，直接在用户机器上操作。技能扩展了它的功能，使其能够与外部服务交互、自动化工作流程并执行专门任务。这个集合帮助用户发现和安装适合其需求的技能，也可以作为 OpenClaw 使用案例的灵感来源。

本列表中的技能来自 ClawHub（OpenClaw 的公共技能注册表）并按类别进行分类，以便于发现。

### 原项目链接

- [GitHub 仓库](https://github.com/VoltAgent/awesome-clawdbot-skills)
- [ClawHub](https://clawhub.ai/)
- [OpenClaw 官方网站](https://openclaw.ai/)

---

以下为原项目文件 README.md 的翻译。

---

<div align="center">

<a href="https://clawskills.sh/">
<img width="1500" height="500" alt="social" src="https://github.com/user-attachments/assets/a6f310af-8fed-4766-9649-b190575b399d" />
</a>

<br/>
<br/>

<div align="center">
    <strong>从 ClawHub 的 6,000 多个条目中精选社区开发的 OpenClaw 技能，按类别整理。
    </strong>
    <br />
    <br />
</div>

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![Skills Count](https://img.shields.io/badge/skills-5238-blue?style=flat-square)](#目录)
[![Last Update](https://img.shields.io/github/last-commit/VoltAgent/awesome-clawdbot-skills?label=Last%20update&style=flat-square)](https://github.com/VoltAgent/awesome-clawdbot-skills/pulls?q=is%3Apr+is%3Amerged+sort%3Aupdated-desc)
[![Discord](https://img.shields.io/discord/1361559153780195478.svg?label=&logo=discord&logoColor=ffffff&color=7389D8&labelColor=6A7EC2)](https://s.voltagent.dev/discord)
[![Official MCP Servers](https://img.shields.io/badge/Official-MCP%20Servers-c2410c?style=flat-square&logo=github&logoColor=white&labelColor=24292f)](https://github.com/VoltAgent/official-mcp-servers)

</div>

<div align="center">
    <strong>More awesome collections for developers</strong>
    <br />
    <br />
</div>

<div align="center">

[![Agent Skills](https://img.shields.io/github/stars/VoltAgent/awesome-agent-skills?style=classic&label=%E2%9A%A1%20Agent%20Skills&color=black)](https://github.com/VoltAgent/awesome-agent-skills)
[![Claude Code Subagents](https://img.shields.io/github/stars/VoltAgent/awesome-claude-code-subagents?style=classic&label=Claude%20Code%20Subagents&color=D97757&logo=claude&logoColor=D97757)](https://github.com/VoltAgent/awesome-claude-code-subagents)
[![Codex Subagents][codex-badge]][codex-link]
[![AI Agent Papers](https://img.shields.io/github/stars/VoltAgent/awesome-ai-agent-papers?style=classic&label=AI%20Agent%20Papers&color=b31b1b&logo=arxiv)](https://github.com/VoltAgent/awesome-ai-agent-papers)

</div>

</div>

</div>


# Awesome OpenClaw Skills

OpenClaw 是一个在本地运行的 AI 助手，直接在您的机器上操作。技能扩展了它的功能，使其能够与外部服务交互、自动化工作流程并执行专门任务。这个集合帮助您发现和安装适合您需求的技能，也可以作为 OpenClaw 使用案例的灵感来源。

本列表中的技能来自 ClawHub（OpenClaw 的公共技能注册表）并按类别进行分类，以便于发现。

## 安装

### OpenClaw CLI

```bash
openclaw skills install <skill-slug>
```

### ClawHub CLI

也可以使用 ClawHub CLI，适用于不在完整 OpenClaw 工作区内、由注册表管理的技能文件夹：

```bash
npx clawhub install <skill-slug>
```

### 手动安装

将技能文件夹复制到以下位置之一：

| 位置 | 路径 |
|----------|------|
| 全局 | `~/.openclaw/skills/` |
| 工作区 | `<project>/skills/` |

优先级：工作区 > 本地 > 捆绑

### 替代方法

您也可以直接将技能的 GitHub 存储库链接粘贴到助手的聊天中，并要求它使用它。助手将在后台自动处理设置。

## 为什么这个列表存在？

OpenClaw 的公共注册表（ClawHub）托管了数千个社区构建的技能。这份精选列表收录了其中最优质的部分。以下是我们过滤掉的内容：

| 过滤器 | 排除 |
|--------|----------|
| 可能的垃圾内容 — 批量账户、机器人账户、测试/垃圾 | 4,065 |
| 重复/相似名称 | 1,040 |
| 低质量或非英语描述 | 851 |
| 加密货币/区块链/金融/交易 | 886 |
| 恶意 — 由研究人员发布的安全审计识别（不包括 VirusTotal） | 373 |
| **未从 OpenClaw 官方技能注册表获取的总数** | **7,215** |

### 想要添加技能？

此列表仅包括已在 [ClawHub](https://clawhub.ai)（OpenClaw 的公共技能注册表）上**发布**的技能。我们不接受指向个人仓库、gist 或任何其他外部来源的链接。如果您的技能尚未发布到 ClawHub，请先在那里发布。

请在您的 PR 描述中附上技能对应的 ClawHub 链接（例如 `https://clawhub.ai/steipete/slack`）——`clawskills.sh` 上的列表由我们单独管理。详情请参阅 [CONTRIBUTING.md](CONTRIBUTING.md)。

## OpenClaw 生态系统工具

### 🕸️ 网页爬取与数据基础设施

AI 代理的能力取决于它能获取到的网页数据。大规模爬取需要应对大量依赖 JavaScript 的页面、轮换代理和反爬虫系统——您可以自己构建这一切，也可以使用一个 API 来处理这些问题，并为您的代理提供干净、可直接使用的数据。

<a href="https://crawlbase.com/?utm_source=awesome-openclaw-skills&utm_medium=sponsorship&utm_campaign=voltagent_2026q3&utm_content=readme_banner">
<picture><source media="(prefers-color-scheme: dark)" srcset="https://cdn.voltagent.dev/awesome-repo/crawlbase-new/crawlbase-sponsor-banner-dark-2760x480%402x.png"><img src="https://cdn.voltagent.dev/awesome-repo/crawlbase-new/crawlbase-sponsor-banner-light-2760x480%402x.png" alt="Crawlbase" width="690" /></picture><br/>
Crawlbase 是受到 70,000 多名开发者信赖的网页数据基础设施：一个 API 即可大规模爬取任意 URL，并支持 JS 渲染、代理轮换和反爬虫处理。其 MCP 服务器为代理提供实时网页访问能力：crawl、crawl_markdown、crawl_screenshot。
</a>

### ☁️ 托管式 AI 主机

Cloudways 是一个托管云主机平台，可用于部署和扩展应用，而无需承担基础设施运维负担。Cloudways Managed AI Agents 让您可以在专用、隔离的基础设施上运行 OpenClaw，并提供托管更新、备份、SSL 和安全控制。使用优惠码 **VOLTAGENT** 可获得 **10 美元主机抵用金**。[注册](https://unified.cloudways.com/signup?id=1258368&coupon=VOLTAGENT&data1=voltagent)。

<a href="https://www.cloudways.com/en/managed-ai-agents.php?id=1258368&data1=voltagent">
<img src="https://cdn.voltagent.dev/awesome-repo/cloudways/cloudway-banner.jpg" alt="Cloudways Managed AI Agents" width="690" /><br/>
在专用、隔离的基础设施上部署 OpenClaw，提供托管更新、备份、SSL 和安全控制。使用优惠码 VOLTAGENT 注册即可获得 10 美元主机抵用金。
</a>

### 🔍 搜索与网络数据

OpenClaw 代理经常需要获取新鲜的真实世界数据 — 搜索结果、商品列表、视频等等。您可以自己抓取和解析这些数据，也可以使用搜索 API，实时返回干净、结构化的数据，无需自己管理代理、验证码或 HTML 解析。

<a href="https://serpapi.com/search-engine-apis?utm_source=awesomeopenclawskills_github">
<img src="https://cdn.voltagent.dev/awesome-repo/serpapi.png" alt="SerpApi"  /><br/>
让 OpenClaw 代理通过单一 API 访问实时的 Google 搜索、YouTube、Amazon 商品和网页搜索数据。
</a>

<div align="center">

<table>
<tr>
<td align="center" width="100%">

<h3>🦞 您可以在上面的部分展示您的 OpenClaw 生态系统工具。</h3>

<p></p>

<sub>仅次于官方 OpenClaw 资源的访问量最高的社区资源</sub>


<a href="https://sponsors.voltagent.dev/#awesome-openclaw-skills"><img src="https://img.shields.io/badge/📩_成为赞助商-联系我们-blue?style=for-the-badge&logoColor=white" alt="成为赞助商" /></a>

</td>
</tr>
</table>

</div>

## 安全注意事项

此列表中的技能是 **经过策划的，而非经过审计的**。它们可能在被添加到此处后由其原始维护者随时更新、修改或替换。

在安装或使用任何代理技能之前，请审查潜在的安全风险并自己验证来源。OpenClaw 与 **VirusTotal** 建立了合作伙伴关系，为技能提供安全扫描，请访问 ClawHub 上的技能页面并检查 VirusTotal 报告，查看它是否被标记为有风险。

**推荐工具：**

- [Snyk Skill Security Scanner](https://github.com/snyk/agent-scan)
- [Agent Trust Hub](https://ai.gendigital.com/agent-trust-hub)

> 代理技能可能包含提示注入、工具中毒、隐藏的恶意软件有效载荷或不安全的数据处理模式。在安装之前始终审查源代码，并自行决定使用技能。

如需更全面地了解 ClawHub 生态系统，请参阅 Trent AI 的 **[ClawHub by the Numbers](https://trent.ai/blog/clawhub-by-the-numbers/)**。

如果您认为此列表中的技能应该被标记或存在安全问题，请 [打开一个问题](https://github.com/VoltAgent/awesome-clawdbot-skills/issues)，以便我们可以审查它。

## 目录

以下 30 个分类共收录 5,238 条技能记录，点击分类名即可查看中文列表。

| 分类 | 条目数 | 分类 | 条目数 |
|---|---:|---|---:|
| [AI 和大语言模型](categories_cn/ai-and-llms.md) | 164 | [营销与销售](categories_cn/marketing-and-sales.md) | 112 |
| [Apple 应用和服务](categories_cn/apple-apps-and-services.md) | 44 | [媒体与流媒体](categories_cn/media-and-streaming.md) | 84 |
| [浏览器与自动化](categories_cn/browser-and-automation.md) | 311 | [Moltbook](categories_cn/moltbook.md) | 36 |
| [日历与日程安排](categories_cn/calendar-and-scheduling.md) | 66 | [笔记与个人知识管理](categories_cn/notes-and-pkm.md) | 70 |
| [Clawdbot 工具](categories_cn/clawdbot-tools.md) | 35 | [PDF & 文档](categories_cn/pdf-and-documents.md) | 103 |
| [CLI 工具](categories_cn/cli-utilities.md) | 170 | [个人发展](categories_cn/personal-development.md) | 50 |
| [编程智能体与 IDE](categories_cn/coding-agents-and-ides.md) | 1165 | [生产力与任务](categories_cn/productivity-and-tasks.md) | 211 |
| [通信](categories_cn/communication.md) | 148 | [搜索与研究](categories_cn/search-and-research.md) | 346 |
| [数据与分析](categories_cn/data-and-analytics.md) | 36 | [安全与密码](categories_cn/security-and-passwords.md) | 56 |
| [DevOps 与云服务](categories_cn/devops-and-cloud.md) | 378 | [自托管与自动化](categories_cn/self-hosted-and-automation.md) | 32 |
| [游戏](categories_cn/gaming.md) | 26 | [购物与电子商务](categories_cn/shopping-and-e-commerce.md) | 48 |
| [Git & GitHub](categories_cn/git-and-github.md) | 155 | [智能家居与物联网](categories_cn/smart-home-and-iot.md) | 40 |
| [健康与健身](categories_cn/health-and-fitness.md) | 84 | [语音与转录](categories_cn/speech-and-transcription.md) | 48 |
| [图像与视频生成](categories_cn/image-and-video-generation.md) | 175 | [交通](categories_cn/transportation.md) | 109 |
| [iOS & macOS 开发](categories_cn/ios-and-macos-development.md) | 29 | [Web 和前端开发](categories_cn/web-and-frontend-development.md) | 907 |

---

## 原项目文档

如需查看原项目的完整英文文档，请访问：

- [README.md (英文原版)](README.md) - 原项目的完整说明文档

原项目由 [VoltAgent](https://github.com/VoltAgent) 维护。
