# 更新日志

本文档记录 awesome-skills-cn 项目的所有重要变更。

格式基于 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.0.0/)，
版本号遵循 [语义化版本](https://semver.org/lang/zh-CN/)。

## [2.40.0] - 2026-12-30

### 新增

- Antigravity 新增 72 份中文文档，覆盖率增至 606/4009。按 README 的统计口径，项目合计已有 6990/10393 份译文。
- 新增 Three.js 系列全部 15 份指南，以及 11 份 Markstream、10 份 OpenType、10 份 GeoPackage、10 份 Remotion 和 4 份 Blender 译文。
- 为 12 份 CrossFrame 技能文档补译英文说明、适用条件和限制等内容，保留上游已有的中文正文。

## [2.39.0] - 2026-12-30

### 新增

- Antigravity 新增 50 份中文译文，涵盖需求访谈、产品需求文档、议题拆分、测试驱动开发、FastAPI、函数式编程、glTF 资源检查和办公协作。现有 534/4009 份译文，项目合计 6918/10393 份。
- README 新增从需求访谈到测试驱动开发的阅读顺序及相关技能链接。

## [2.38.0] - 2026-12-29

### 新增

- Antigravity 新增 36 份中文译文，包括 12 个 Effect 开发技能，以及领域驱动设计、分布式追踪、数据质量、调试和界面设计等主题。Antigravity 已翻译 484/4009 个技能，项目合计已有 6868/10393 份译文。

### 修复

- 修正 Claude API 中文文档中混入定价表的思考配置，去除重复的模型行，补齐 Haiku 5.5 的思考配置，并按英文原文统一模型顺序。

## [2.37.0] - 2026-12-28

### 新增

- Antigravity 新增 51 份中文译文，涵盖 44 个 Blender 美术与场景设计技能、7 个代码文档、重构、审查等技能。上游移除 `auri-core` 后，当前共有 448/4009 份译文。
- 新增 Obsidian Headless 技能和插件说明的中文翻译，将原有 6 份译文迁入 `plugins/obsidian/skills/`。

### 变更

- 同步 11 个上游仓库，其中 9 个有更新。Composio 和 OpenAI 仓库没有新提交。
- OpenClaw 的 30 个分类补入 39 条中文记录，移除 3 条旧记录，共 5238 条。中文目录与分类页现可双向跳转。
- 更新 Anthropic、Hugging Face、UI/UX Pro Max 和 Vercel 的相关中文说明，清理失效的技能链接。Hugging Face 主技能目录现有 18 个技能。
- 翻译进度按主技能目录和 OpenClaw 分类条目统计。Composio 计入全部 864 个技能，项目合计已有 6832/10393 份译文。覆盖率仅表示已有译文，部分旧译文仍需按新版原文复核。

## [2.36.0] - 2026-10-07
### 新增
 - 新增 antigravity-awesome-skills 首批 398 个技能的中文翻译

### 修复
 - 补入被根目录 `build/` 忽略规则遗漏的 antigravity-awesome-skills `build` 技能源文件及参考文档

### 变更
 - 更新主 README.md 中 antigravity-awesome-skills 的技能总数与翻译进度（398/2652），项目总翻译进度更新为 6720/8974

## [2.35.0] - 2026-10-06
### 修复
 - 修复 test_run.py 只覆盖复制、从不删除文件，导致上游已删除/改名的技能（及其 SKILL_CN.md）一直残留的问题：同步后会自动清理上游已不存在的文件（保留原文仍存在的翻译文件）；本次共清理 9473 个过期文件（含 66 个过期的 _CN.md）
 - 修复 composio-skills 中 253 个自动化技能的 description 未翻译、正文含大段英文的问题（历史遗留），已全部重新翻译
 - 修复 anthropics-skills（skill-creator、algorithmic-art）、openai-skills（gh-address-comments、yeet）、huggingface-skills（huggingface-datasets）中翻译缺失/截断/结构不一致的问题
 - 修复 obsidian-skills README_CN 中 defuddle 链接指向错误仓库、vercel-labs-skills README_CN 中表格转义错误等翻译问题
 - 修复主 README.md 中 claude-scientific-skills 目录路径（scientific-skills → skills）及已不存在的技能链接

### 变更
 - 所有项目+翻译更新至最新版本
   - anthropics-skills/（新增 academy-guide、discernment-nudge；重译 claude-api、docx、pptx、xlsx、frontend-design）
   - antigravity-awesome-skills/
   - awesome-openclaw-skills/（同步分类列表，共 5202 个技能）
   - claude-scientific-skills/（重译/新增 155 个技能及 README_CN，当前共 177 个技能）
   - composiohq-awesome-claude-skills/
   - huggingface-skills/（新增 hf-cloud-*、hf-mem 等，当前共 25 个技能）
   - obsidian-skills/（新增 knap）
   - openai-skills/（新增 define-goal、hatch-pet、plugin-creator 等；该上游仓库已标记弃用，已删除上游移除的技能）
   - ui-ux-pro-max-skill/（重译 banner-design，同步 README_CN 及各子技能）
   - vercel-labs-agent-skills/（新增 vercel-optimize、writing-guidelines；同步 react-view-transitions）
   - vercel-labs-skills/
 - 更新主 README.md 的技能数量与翻译进度（antigravity-awesome-skills 实际为 2552 个技能，仍未翻译）

## [2.34.0] - 2026-07-16
### 修复
 - 修复 test_run.py 在 Windows 终端下打印 ✓/✗ 符号时因 GBK 编码崩溃的问题，改为强制 UTF-8 输出
 - 修复 antigravity-awesome-skills 源仓库存在大量未提交本地改动导致 git pull 失败的问题
 - 修复 ui-ux-pro-max-skill 中 data/scripts 目录与历史遗留符号链接占位文件冲突导致复制失败的问题

### 变更
 - 所有项目+翻译更新至最新版本
   - anthropics-skills/
   - antigravity-awesome-skills/
   - awesome-openclaw-skills/
   - claude-scientific-skills/
   - composiohq-awesome-claude-skills/
   - huggingface-skills/
   - obsidian-skills/
   - openai-skills/
   - ui-ux-pro-max-skills/
   - vercel-labs-agent-skills/
   - vercel-labs-skills/
 - 校对并同步 159 个 SKILL_CN.md 文件，使其与本次更新后的英文 SKILL.md 保持一致
 - 校对并同步 9 个 README_CN.md / AGENTS_CN.md 文件（claude-scientific-skills、huggingface-skills、ui-ux-pro-max-skill、vercel-labs-skills、vercel-labs-agent-skills、obsidian-skills、openai-skills、awesome-openclaw-skills）
 - 全面对齐 awesome-openclaw-skills 项目的 categories_cn/*.md 与 categories/*.md：
   - 修复此前遗留的翻译缺口，共补齐 859 条技能记录，其中 815 条集中在 coding-agents-and-ides.md（该分类此前仅翻译了 347/1162 条）
   - 修正 awesome-openclaw-skills 真实技能总数为 5180（此前 README 记录的 5816 与实际条目数不符）
   - 更新主 README.md 中 awesome-openclaw-skills 各分类的技能计数及项目总计（7245，已完成 6277）


### 变更
 - 所有项目+翻译更新至最新版本
   - anthropics-skills/
   - antigravity-awesome-skills/
   - awesome-openclaw-skills/
   - claude-scientific-skills/
   - composiohq-awesome-claude-skills/
   - huggingface-skills/
   - obsidian-skills/
   - openai-skills/
   - ui-ux-pro-max-skills/
   - vercel-labs-agent-skills/
   - vercel-labs-skills/

## [2.32.0] - 2026-04-30
### 变更
 - 所有项目+翻译更新至最新版本
   - anthropics-skills/
   - antigravity-awesome-skills/
   - awesome-openclaw-skills/
   - claude-scientific-skills/
   - composiohq-awesome-claude-skills/
   - huggingface-skills/
   - obsidian-skills/
   - openai-skills/
   - ui-ux-pro-max-skills/
   - vercel-labs-agent-skills/
   - vercel-labs-skills/

## [2.31.0] - 2026-04-25
### 变更
 - 所有项目+翻译更新至最新版本
   - anthropics-skills/
   - antigravity-awesome-skills/
   - awesome-openclaw-skills/
   - claude-scientific-skills/
   - composiohq-awesome-claude-skills/
   - huggingface-skills/
   - obsidian-skills/
   - openai-skills/
   - ui-ux-pro-max-skills/
   - vercel-labs-agent-skills/
   - vercel-labs-skills/

## [2.30.0] - 2026-04-18
### 变更
 - 所有项目+翻译更新至最新版本
   - anthropics-skills/
   - antigravity-awesome-skills/
   - awesome-openclaw-skills/
   - claude-scientific-skills/
   - composiohq-awesome-claude-skills/
   - huggingface-skills/
   - obsidian-skills/
   - openai-skills/
   - ui-ux-pro-max-skills/
   - vercel-labs-agent-skills/
   - vercel-labs-skills/


## [2.29.0] - 2026-04-13
### 变更
 - 所有项目+翻译更新至最新版本
   - anthropics-skills/
   - antigravity-awesome-skills/
   - awesome-openclaw-skills/
   - claude-scientific-skills/
   - composiohq-awesome-claude-skills/
   - huggingface-skills/
   - obsidian-skills/
   - openai-skills/
   - ui-ux-pro-max-skills/
   - vercel-labs-agent-skills/
   - vercel-labs-skills/


## [2.28.0] - 2026-04-08
### 变更
 - 所有项目+翻译更新至最新版本
   - anthropics-skills/
   - antigravity-awesome-skills/
   - awesome-openclaw-skills/
   - claude-scientific-skills/
   - composiohq-awesome-claude-skills/
   - huggingface-skills/
   - obsidian-skills/
   - openai-skills/
   - ui-ux-pro-max-skills/
   - vercel-labs-agent-skills/
   - vercel-labs-skills/

## [2.27.0] - 2026-03-31
### 新增
 - 完成composiohq-awesome-claude-skills项目的SKILL中文翻译，共计 800+ skills.

## [2.26.0] - 2026-03-27
### 变更
 - 更新所有项目+翻译至最新版本
   - anthropics-skills/
   - antigravity-awesome-skills/
   - awesome-openclaw-skills/
   - claude-scientific-skills/
   - composiohq-awesome-claude-skills/
   - huggingface-skills/
   - obsidian-skills/
   - openai-skills/
   - ui-ux-pro-max-skills/
   - vercel-labs-agent-skills/
   - vercel-labs-skills/

## [2.25.0] - 2026-03-24
### 变更
 - 更新所有项目+翻译至最新版本
   - anthropics-skills/
   - antigravity-awesome-skills/
   - awesome-openclaw-skills/
   - claude-scientific-skills/
   - composiohq-awesome-claude-skills/
   - huggingface-skills/
   - obsidian-skills/
   - openai-skills/
   - ui-ux-pro-max-skills/
   - vercel-labs-agent-skills/
   - vercel-labs-skills/

## [2.24.0] - 2026-03-22
### 变更
 - 更新所有项目至最新版本
   - anthropics-skills/
   - antigravity-awesome-skills/
   - awesome-openclaw-skills/
   - claude-scientific-skills/
   - composiohq-awesome-claude-skills/
   - huggingface-skills/
   - obsidian-skills/
   - openai-skills/
   - ui-ux-pro-max-skills/
   - vercel-labs-agent-skills/
   - vercel-labs-skills/

## [2.23.0] - 2026-03-22
0320翻译出错，回退版本

## [2.22.0] - 2026-03-20

### 变更
- 更新所有项目至最新版本：
  - anthropics-skills (Already up to date)
  - claude-scientific-skills (Already up to date)
  - composiohq-awesome-claude-skills (Already up to date)
  - huggingface-skills (Already up to date)
  - obsidian-skills (Already up to date)
  - openai-skills (Already up to date)
  - vercel-labs-agent-skills (Fast-forward 更新，新增 vercel-cli-with-tokens 技能)
  - vercel-labs-skills (Fast-forward 更新，10个文件变更)

- 更新翻译文件以保持与 SKILL.md 的同步：
  - 递归检查并更新 9 个子文件夹中的 SKILL.md 和 README.md 文件
  - 更新对应 SKILL_CN.md 和 README_CN.md 文件
  - 更新 awesome-openclaw-skills/categories/ 下的文件和对应翻译文件

## [2.21.0] - 2026-03-19

### 新增
- 完成 awesome-openclaw-skills 项目的最后一个分类文件中文翻译：
  - [search-and-research](awesome-openclaw-skills/categories_cn/search-and-research.md) (352个技能)

### 变更
- 更新翻译进度表格：
  - awesome-openclaw-skills：从 5019/5816 进行中改为 5816/5816 已完成
  - 总计：已完成翻译从 5292 个增加到 6163 个

## [2.20.0] - 2026-03-19

### 变更
- 修正 awesome-openclaw-skills 项目的翻译统计：
  - 已完成翻译的技能数量从 925 个更正为 5019 个
  - 完成了 29 个分类文件的中文翻译，包括：
    - web-and-frontend-development (925个技能)
    - speech-and-transcription (45个技能)
    - transportation (110个技能)
    - gaming (35个技能)
    - moltbook (44个技能)
    - ai-and-llms (184个技能)
    - browser-and-automation (320个技能)
    - coding-agents-and-ides (1200个技能)
    - data-and-analytics (41个技能)
    - devops-and-cloud (392个技能)
    - image-and-video-generation (169个技能)
    - pdf-and-documents (110个技能)
    - productivity-and-tasks (204个技能)
    - apple-apps-and-services (44个技能)
    - calendar-and-scheduling (65个技能)
    - clawdbot-tools (36个技能)
    - cli-utilities (180个技能)
    - communication (145个技能)
    - git-and-github (166个技能)
    - health-and-fitness (84个技能)
    - ios-and-macos-development (29个技能)
    - marketing-and-sales (103个技能)
    - media-and-streaming (84个技能)
    - notes-and-pkm (71个技能)
    - personal-development (51个技能)
    - security-and-passwords (54个技能)
    - self-hosted-and-automation (33个技能)
    - shopping-and-e-commerce (51个技能)
    - smart-home-and-iot (43个技能)
- 更新翻译进度表格：
  - awesome-openclaw-skills：从 925/5816 进行中改为 5019/5816 进行中
  - 总计：已完成翻译从 1221 个增加到 5292 个

## [2.19.0] - 2026-03-17

### 新增
- 完成 awesome-openclaw-skills 项目的 3 个分类文件中文翻译：
  - [web-and-frontend-development](awesome-openclaw-skills/categories_cn/web-and-frontend-development.md) (925个技能)
  - [speech-and-transcription](awesome-openclaw-skills/categories_cn/speech-and-transcription.md) (45个技能)
  - [transportation](awesome-openclaw-skills/categories_cn/transportation.md) (110个技能)
- 创建 [awesome-openclaw-skills/README_CN.md](awesome-openclaw-skills/README_CN.md) - 项目说明文档中文翻译

### 变更
- 更新翻译进度表格：
  - awesome-openclaw-skills：从 0/5816 未开始改为 925/5816 进行中
  - 总计：已完成翻译从 296 个增加到 1221 个

## [2.18.0] - 2026-03-16

### 变更
- 更新所有项目至最新版本：
  - anthropics-skills (Already up to date)
  - antigravity-awesome-skills (Fast-forward 更新，124个文件变更)
  - awesome-openclaw-skills (Fast-forward 更新，24个文件变更)
  - claude-scientific-skills (Already up to date)
  - composiohq-awesome-claude-skills (Already up to date)
  - huggingface-skills (Fast-forward 更新，1个文件变更)
  - obsidian-skills (Already up to date)
  - openai-skills (Already up to date)
  - ui-ux-pro-max-skill (Already up to date)
  - vercel-labs-agent-skills (Fast-forward 更新，7个文件变更)
  - vercel-labs-skills (Fast-forward 更新，11个文件变更)

- 更新 SKILL_CN.md 文件以保持与 SKILL.md 的同步：
  - [hf-cli/SKILL_CN.md](huggingface-skills/skills/hf-cli/SKILL_CN.md) - 更新版本号至 v1.7.1，添加新命令 `hf extensions search`，修正命令名称（如 `list` 替代 `ls`）
  - [react-best-practices/SKILL_CN.md](vercel-labs-agent-skills/skills/react-best-practices/SKILL_CN.md) - 更新规则数量从 57 条增加到 62 条，添加新规则（如 `server-hoist-static-io`、`rerender-no-inline-components`、`rendering-resource-hints`、`rendering-script-defer-async`、`js-flatmap-filter`）

## [2.17.0] - 2026-03-14

### 新增
- 完成 claude-scientific-skills 项目的全部 179 个 SKILL 中文翻译
  - 涵盖生物信息学、化学、医学、机器学习等领域的科学研究技能
  - 包括 adaptyv、alphafold-database、cbioportal-database、deepchem、neuropixels-analysis 等重要技能

### 变更
- 更新翻译进度表格：
  - claude-scientific-skills：从 91/175 进行中改为 179/179 已完成
  - 总计：已完成翻译从 192 个增加到 296 个

## [2.16.0] - 2026-03-12

### 新增
- 完成 3 个 SKILL 的中文翻译：
  - [brand/SKILL_CN.md](ui-ux-pro-max-skill/.claude/skills/brand/SKILL_CN.md) - 品牌管理技能
  - [hf-mcp/SKILL_CN.md](huggingface-skills/hf-mcp/skills/hf-mcp/SKILL_CN.md) - Hugging Face MCP服务器技能
  - [hugging-face-vision-trainer/SKILL_CN.md](huggingface-skills/skills/hugging-face-vision-trainer/SKILL_CN.md) - 视觉模型训练技能

### 变更
- 执行 test_run.py 脚本，更新所有项目至最新版本：
  - anthropics-skills (Already up to date)
  - antigravity-awesome-skills (Fast-forward 更新，新增多个技能)
  - claude-scientific-skills (Fast-forward 更新，新增 arxiv-database 技能)
  - composiohq-awesome-claude-skills (Already up to date)
  - huggingface-skills (Fast-forward 更新，删除部分技能文件)
  - obsidian-skills (Already up to date)
  - openai-skills (Fast-forward 更新，修改 2 个技能文件)
  - ui-ux-pro-max-skill (Already up to date)
  - vercel-labs-agent-skills (Already up to date)
  - vercel-labs-skills (Fast-forward 更新，修改多个源文件)
  - awesome-openclaw-skills (Fast-forward 更新，修改 README.md)

- 更新翻译进度表格：
  - ui-ux-pro-max-skill：从 1/1 已完成改为 7/7 已完成
  - huggingface-skills：从 10/10 已完成改为 14/14 已完成
  - vercel-labs-agent-skills：从 5/5 已完成改为 6/6 已完成
  - obsidian-skills：从 ✓ README 翻译改为 5/5 已完成
  - 总计：从 7213+ 个技能增加到 7229+ 个技能

## [2.15.0] - 2026-03-11

### 新增
- 完成 3 个 Claude Scientific SKILL 的中文翻译：
  - [neuropixels-analysis/SKILL_CN.md](claude-scientific-skills/scientific-skills/neuropixels-analysis/SKILL_CN.md) - Neuropixels神经记录分析
  - [neurokit2/SKILL_CN.md](claude-scientific-skills/scientific-skills/neurokit2/SKILL_CN.md) - 生理信号处理工具包
  - [networkx/SKILL_CN.md](claude-scientific-skills/scientific-skills/networkx/SKILL_CN.md) - 复杂网络和图分析工具包

### 变更
- 更新翻译进度表格，claude-scientific-skills 从 43/175 改为 46/175 进行中
- 更新翻译进度表格，已完成翻译从 119 个增加到 122 个
- 更新 claude-scientific-skills 技能列表，添加已翻译的 3 个新技能

## [2.14.0] - 2026-03-10

### 变更
- 更新翻译进度表格，claude-scientific-skills 从 6/170 改为 43/175 进行中
- 更新翻译进度表格，已完成翻译从 82 个增加到 119 个
- 更新 claude-scientific-skills 技能列表，添加已翻译的 37 个新技能
- 新增已翻译技能包括：astropy、benchling-integration、bgpt-paper-search、bindingdb-database、biopython、biorxiv-database、bioservices、brenda-database、cbioportal-database、cellxgene-census、chembl-database、cirq、citation-management、clinical-decision-support、clinical-reports、clinicaltrials-database、clinpgx-database、clinvar-database、cobrapy、consciousness-council、cosmic-database、dask、datacommons-client、datamol、deepchem、deeptools、denario、depmap、dhdna-profiler、diffdock、dnanexus-integration、docx、document-skills/docx、document-skills/pdf、document-skills/pptx、document-skills/xlsx、drugbank-database、edgartools、ena-database、ensembl-database、esm、etetoolkit、exploratory-data-analysis

## [2.13.0] - 2026-03-10

### 新增
- 完成 6 个 Claude Scientific SKILL 的中文翻译：
  - [adaptyv/SKILL_CN.md](claude-scientific-skills/scientific-skills/adaptyv/SKILL_CN.md) - Adaptyv 蛋白质设计平台
  - [aeon/SKILL_CN.md](claude-scientific-skills/scientific-skills/aeon/SKILL_CN.md) - Aeon 时间序列机器学习
  - [alpha-vantage/SKILL_CN.md](claude-scientific-skills/scientific-skills/alpha-vantage/SKILL_CN.md) - Alpha Vantage 金融数据 API
  - [alphafold-database/SKILL_CN.md](claude-scientific-skills/scientific-skills/alphafold-database/SKILL_CN.md) - AlphaFold 蛋白质结构数据库
  - [anndata/SKILL_CN.md](claude-scientific-skills/scientific-skills/anndata/SKILL_CN.md) - AnnData 单细胞数据结构
  - [arboreto/SKILL_CN.md](claude-scientific-skills/scientific-skills/arboreto/SKILL_CN.md) - Arboreto 基因调控网络推断

### 变更
- 更新翻译进度表格，claude-scientific-skills 从 0/170 改为 6/170 进行中
- 更新翻译进度表格，已完成翻译从 76 个增加到 82 个
- 更新 claude-scientific-skills 技能列表，添加已翻译的 6 个技能

## [2.12.0] - 2026-03-06

### 新增
- 完成 1 个新的 Hugging Face SKILL 的中文翻译：
  - [hugging-face-dataset-viewer/SKILL_CN.md](huggingface-skills/skills/hugging-face-dataset-viewer/SKILL_CN.md) - 数据集查看器 API 工作流

### 变更
- 更新翻译进度表格，huggingface-skills 从 9/9 改为 10/10 已完成
- 更新翻译进度表格，已完成翻译从 75 个增加到 76 个
- 更新项目简介，huggingface-skills 从 9 个技能增加到 10 个技能
- 更新 huggingface-skills 技能列表，添加 hugging-face-dataset-viewer 技能

## [2.11.0] - 2026-03-06

### 变更
- 更新所有项目文件至最新版本：
  - [anthropics-skills](anthropics-skills/)
  - [antigravity-awesome-skills](antigravity-awesome-skills/)
  - [claude-scientific-skills](claude-scientific-skills/)
  - [composiohq-awesome-claude-skills](composiohq-awesome-claude-skills/)
  - [huggingface-skills](huggingface-skills/)
  - [obsidian-skills](obsidian-skills/)
  - [openai-skills](openai-skills/)
  - [ui-ux-pro-max-skill](ui-ux-pro-max-skill/)
  - [vercel-labs-agent-skills](vercel-labs-agent-skills/)
  - [vercel-labs-skills](vercel-labs-skills/)
  - [voltagent-awesome-openclaw-skills](voltagent-awesome-openclaw-skills/)

## [2.10.0] - 2026-03-06

### 新增
- 完成 6 个 OpenAI SKILL 的中文翻译：
  - [openai-docs/SKILL_CN.md](openai-skills/skills/.system/openai-docs/SKILL_CN.md) - OpenAI 文档查询（系统级）
  - [aspnet-core/SKILL_CN.md](openai-skills/skills/.curated/aspnet-core/SKILL_CN.md) - ASP.NET Core 应用开发
  - [chatgpt-apps/SKILL_CN.md](openai-skills/skills/.curated/chatgpt-apps/SKILL_CN.md) - ChatGPT 应用开发
  - [playwright-interactive/SKILL_CN.md](openai-skills/skills/.curated/playwright-interactive/SKILL_CN.md) - Playwright 交互式调试
  - [slides/SKILL_CN.md](openai-skills/skills/.curated/slides/SKILL_CN.md) - 演示文稿创建
  - [winui-app/SKILL_CN.md](openai-skills/skills/.curated/winui-app/SKILL_CN.md) - WinUI 3 应用开发

### 变更
- 更新翻译进度表格，openai-skills 从 31/31 改为 37/37 已完成
- 更新翻译进度表格，已完成翻译从 69 个增加到 75 个

## [2.9.0] - 2026-03-06

### 新增
- 完成 5 个 Obsidian SKILL 的中文翻译：
  - [obsidian-markdown/SKILL_CN.md](obsidian-skills/skills/obsidian-markdown/SKILL_CN.md) - 创建和编辑 Obsidian Flavored Markdown 文档
  - [obsidian-bases/SKILL_CN.md](obsidian-skills/skills/obsidian-bases/SKILL_CN.md) - 创建和编辑 Obsidian Bases 数据库
  - [json-canvas/SKILL_CN.md](obsidian-skills/skills/json-canvas/SKILL_CN.md) - 创建和编辑 JSON Canvas 文件
  - [obsidian-cli/SKILL_CN.md](obsidian-skills/skills/obsidian-cli/SKILL_CN.md) - 通过 Obsidian CLI 与 Obsidian vault 交互
  - [defuddle/SKILL_CN.md](obsidian-skills/skills/defuddle/SKILL_CN.md) - 从网页提取干净的 Markdown 内容

### 变更
- 更新翻译进度表格，obsidian-skills 从 0/5 改为 5/5 已完成
- 更新翻译进度表格，已完成翻译从 64 个增加到 69 个

## [2.8.0] - 2026-03-06

### 新增
- 完成 1 个新的 Anthropic SKILL 的中文翻译：
  - [claude-api/SKILL_CN.md](anthropics-skills/skills/claude-api/SKILL_CN.md) - Claude API 和 Agent SDK

### 变更
- 更新项目简介，anthropics-skills 从 16 个技能增加到 17 个技能
- 更新翻译进度表格，从 7200+ 个技能增加到 7200+ 个技能，已完成翻译从 63 个增加到 64 个
- 更新 anthropics-skills 技能列表，添加 claude-api 技能
- 将所有项目的 GitHub Stars 徽章服务从 shields.io 更换为 badgen.net，提高稳定性和加载速度

## [2.7.0] - 2026-03-04

### 新增
- 添加 1 个新的 SKILL 项目到翻译项目：
  - [obsidian-skills](obsidian-skills/) - Obsidian 笔记应用技能集合，包含 Markdown 编辑、Bases 数据库、JSON Canvas、CLI 交互等（5个技能）

### 变更
- 更新项目简介，添加 obsidian-skills 项目的描述
- 更新翻译进度表格，从 7200+ 个技能增加到 7205+ 个技能
- 更新致谢部分，添加 obsidian-skills 项目的致谢信息

## [2.6.0] - 2026-03-04

### 新增
- 添加 3 个新的 SKILL 项目到翻译项目：
  - [claude-scientific-skills](claude-scientific-skills/) - 科学研究技能集合，涵盖生物信息学、化学、医学、机器学习等领域（170个技能）
  - [composiohq-awesome-claude-skills](composiohq-awesome-claude-skills/) - Claude 技能集合，包含文档处理、开发工具、数据分析、业务营销等（200+个技能）
  - [voltagent-awesome-openclaw-skills](voltagent-awesome-openclaw-skills/) - OpenClaw 技能集合，涵盖 AI/LLM、浏览器自动化、开发工具、数据分析等领域（5816个技能）

### 变更
- 更新项目简介，添加3个新项目的描述
- 更新翻译进度表格，从 1031 个技能增加到 7200+ 个技能
- 更新致谢部分，添加3个新项目的致谢信息
- 为所有项目添加 GitHub Stars 徽章，实时显示 Star 数量（使用 badgen.net 服务）

## [2.5.0] - 2026-03-03

### 新增
- 完成 31 个 OpenAI Skills SKILL 的中文翻译：
  - [skill-installer/SKILL_CN.md](openai-skills/skills/.system/skill-installer/SKILL_CN.md) - 技能安装器
  - [skill-creator/SKILL_CN.md](openai-skills/skills/.system/skill-creator/SKILL_CN.md) - 技能创建器
  - [vercel-deploy/SKILL_CN.md](openai-skills/skills/.curated/vercel-deploy/SKILL_CN.md) - Vercel 部署
  - [netlify-deploy/SKILL_CN.md](openai-skills/skills/.curated/netlify-deploy/SKILL_CN.md) - Netlify 部署
  - [render-deploy/SKILL_CN.md](openai-skills/skills/.curated/render-deploy/SKILL_CN.md) - Render 部署
  - [develop-web-game/SKILL_CN.md](openai-skills/skills/.curated/develop-web-game/SKILL_CN.md) - Web 游戏开发
  - [playwright/SKILL_CN.md](openai-skills/skills/.curated/playwright/SKILL_CN.md) - Playwright 浏览器自动化
  - [pdf/SKILL_CN.md](openai-skills/skills/.curated/pdf/SKILL_CN.md) - PDF 处理
  - [screenshot/SKILL_CN.md](openai-skills/skills/.curated/screenshot/SKILL_CN.md) - 屏幕截图
  - [imagegen/SKILL_CN.md](openai-skills/skills/.curated/imagegen/SKILL_CN.md) - 图像生成
  - [gh-fix-ci/SKILL_CN.md](openai-skills/skills/.curated/gh-fix-ci/SKILL_CN.md) - GitHub CI 修复
  - [transcribe/SKILL_CN.md](openai-skills/skills/.curated/transcribe/SKILL_CN.md) - 音频转录
  - [speech/SKILL_CN.md](openai-skills/skills/.curated/speech/SKILL_CN.md) - 语音生成
  - [spreadsheet/SKILL_CN.md](openai-skills/skills/.curated/spreadsheet/SKILL_CN.md) - 电子表格处理
  - [jupyter-notebook/SKILL_CN.md](openai-skills/skills/.curated/jupyter-notebook/SKILL_CN.md) - Jupyter 笔记本
  - [openai-docs/SKILL_CN.md](openai-skills/skills/.curated/openai-docs/SKILL_CN.md) - OpenAI 文档查询
  - [linear/SKILL_CN.md](openai-skills/skills/.curated/linear/SKILL_CN.md) - Linear 项目管理
  - [sentry/SKILL_CN.md](openai-skills/skills/.curated/sentry/SKILL_CN.md) - Sentry 监控
  - [security-best-practices/SKILL_CN.md](openai-skills/skills/.curated/security-best-practices/SKILL_CN.md) - 安全最佳实践
  - [security-threat-model/SKILL_CN.md](openai-skills/skills/.curated/security-threat-model/SKILL_CN.md) - 安全威胁建模
  - [security-ownership-map/SKILL_CN.md](openai-skills/skills/.curated/security-ownership-map/SKILL_CN.md) - 安全所有权映射
  - [notion-knowledge-capture/SKILL_CN.md](openai-skills/skills/.curated/notion-knowledge-capture/SKILL_CN.md) - Notion 知识捕获
  - [notion-meeting-intelligence/SKILL_CN.md](openai-skills/skills/.curated/notion-meeting-intelligence/SKILL_CN.md) - Notion 会议智能
  - [notion-research-documentation/SKILL_CN.md](openai-skills/skills/.curated/notion-research-documentation/SKILL_CN.md) - Notion 研究文档
  - [notion-spec-to-implementation/SKILL_CN.md](openai-skills/skills/.curated/notion-spec-to-implementation/SKILL_CN.md) - Notion 规格到实施
  - [yeet/SKILL_CN.md](openai-skills/skills/.curated/yeet/SKILL_CN.md) - Git 提交流程
  - [sora/SKILL_CN.md](openai-skills/skills/.curated/sora/SKILL_CN.md) - Sora 视频生成
  - [cloudflare-deploy/SKILL_CN.md](openai-skills/skills/.curated/cloudflare-deploy/SKILL_CN.md) - Cloudflare 部署工具
  - [develop-web-game/SKILL_CN.md](openai-skills/skills/.curated/develop-web-game/SKILL_CN.md) - Web 游戏开发
  - [doc/SKILL_CN.md](openai-skills/skills/.curated/doc/SKILL_CN.md) - DOCX 文档处理
  - [figma/SKILL_CN.md](openai-skills/skills/.curated/figma/SKILL_CN.md) - Figma 设计工具
  - [figma-implement-design/SKILL_CN.md](openai-skills/skills/.curated/figma-implement-design/SKILL_CN.md) - Figma 设计实现
  - [gh-address-comments/SKILL_CN.md](openai-skills/skills/.curated/gh-address-comments/SKILL_CN.md) - GitHub 评论处理
- 创建 [openai-skills/README_CN.md](openai-skills/README_CN.md) - 项目说明文档中文翻译

### 变更
- 更新项目结构，添加 openai-skills 完整目录结构
- 更新翻译进度表格：openai-skills 从 "6/31 进行中" 改为 "31/31 已完成"

## [2.4.0] - 2026-03-03

### 新增
- 完成 9 个 Hugging Face SKILL 的中文翻译：
  - [huggingface-gradio/SKILL_CN.md](huggingface-skills/skills/huggingface-gradio/SKILL_CN.md) - Gradio Web UI 构建
  - [hugging-face-cli/SKILL_CN.md](huggingface-skills/skills/hugging-face-cli/SKILL_CN.md) - Hugging Face CLI 操作
  - [hugging-face-datasets/SKILL_CN.md](huggingface-skills/skills/hugging-face-datasets/SKILL_CN.md) - 数据集创建和管理
  - [hugging-face-evaluation/SKILL_CN.md](huggingface-skills/skills/hugging-face-evaluation/SKILL_CN.md) - 模型评估管理
  - [hugging-face-jobs/SKILL_CN.md](huggingface-skills/skills/hugging-face-jobs/SKILL_CN.md) - Hugging Face Jobs 计算任务
  - [hugging-face-model-trainer/SKILL_CN.md](huggingface-skills/skills/hugging-face-model-trainer/SKILL_CN.md) - 模型训练和微调
  - [hugging-face-paper-publisher/SKILL_CN.md](huggingface-skills/skills/hugging-face-paper-publisher/SKILL_CN.md) - 研究论文发布
  - [hugging-face-tool-builder/SKILL_CN.md](huggingface-skills/skills/hugging-face-tool-builder/SKILL_CN.md) - API 工具构建
  - [hugging-face-trackio/SKILL_CN.md](huggingface-skills/skills/hugging-face-trackio/SKILL_CN.md) - ML 实验跟踪
- 创建 [huggingface-skills/README_CN.md](huggingface-skills/README_CN.md) - 项目说明文档中文翻译

## [2.0.0] - 2026-03-02

### 变更
- 移除原翻译文件 claude-code-skills-cn、ui-ux-pro-max-skill-cn、vercel-agent-skills-cn、vercel-skills-cn，改为在原项目文件夹下新增对应中文翻译。
- [ui-ux-pro-max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) 的中文翻译变更至原项目文件目录：
  - [README_CN.md](ui-ux-pro-max-skill/README_CN.md) - 项目说明文档翻译
  - [SKILL_CN.md](ui-ux-pro-max-skill/.claude/skills/ui-ux-pro-max/SKILL_CN.md) - 技能说明文档翻译
- [vercel-labs/skills](https://github.com/vercel-labs/skills) 的中文翻译变更至原项目文件目录：
  - [README_CN.md](vercel-labs-skills/README_CN.md) - 项目说明文档翻译
  - [find-skills/SKILL_CN.md](vercel-labs-skills/skills/find-skills/SKILL_CN.md) - 技能说明文档翻译
- [claude-code-skills](https://github.com/anthropics/claude-code-skills) 的中文翻译变更至原项目文件目录：
  - [algorithmic-art/SKILL_CN.md](anthropics-skills/skills/algorithmic-art/SKILL_CN.md) - 算法艺术生成
  - [brand-guidelines/SKILL_CN.md](anthropics-skills/skills/brand-guidelines/SKILL_CN.md) - 品牌指南
  - [canvas-design/SKILL_CN.md](anthropics-skills/skills/canvas-design/SKILL_CN.md) - Canvas 设计
  - [doc-coauthoring/SKILL_CN.md](anthropics-skills/skills/doc-coauthoring/SKILL_CN.md) - 文档协作
  - [docx/SKILL_CN.md](anthropics-skills/skills/docx/SKILL_CN.md) - Word 文档处理
  - [frontend-design/SKILL_CN.md](anthropics-skills/skills/frontend-design/SKILL_CN.md) - 前端设计
  - [internal-comms/SKILL_CN.md](anthropics-skills/skills/internal-comms/SKILL_CN.md) - 内部沟通
  - [mcp-builder/SKILL_CN.md](anthropics-skills/skills/mcp-builder/SKILL_CN.md) - MCP 服务器开发指南
  - [pdf/SKILL_CN.md](anthropics-skills/skills/pdf/SKILL_CN.md) - PDF 处理
  - [pptx/SKILL_CN.md](anthropics-skills/skills/pptx/SKILL_CN.md) - PowerPoint 处理
  - [skill-creator/SKILL_CN.md](anthropics-skills/skills/skill-creator/SKILL_CN.md) - SKILL 创建指南
  - [slack-gif-creator/SKILL_CN.md](anthropics-skills/skills/slack-gif-creator/SKILL_CN.md) - Slack GIF 创建器
  - [theme-factory/SKILL_CN.md](anthropics-skills/skills/theme-factory/SKILL_CN.md) - 主题工厂
  - [web-artifacts-builder/SKILL_CN.md](anthropics-skills/skills/web-artifacts-builder/SKILL_CN.md) - Web 构建器
  - [webapp-testing/SKILL_CN.md](anthropics-skills/skills/webapp-testing/SKILL_CN.md) - Web 应用测试
  - [xlsx/SKILL_CN.md](anthropics-skills/skills/xlsx/SKILL_CN.md) - Excel 处理
  

## [1.0.0]

### 新增
- 完成 23 个 SKILL 的中文翻译：claude-code-skills-cn、ui-ux-pro-max-skill-cn、vercel-agent-skills-cn、vercel-skills-cn


### 文档
- 初始化项目结构
- 添加翻译进度统计
- 添加使用说明和贡献指南
- 创建 CHANGELOG.md 更新日志

---

## 变更类型说明

- **新增** - 新增的功能
- **变更** - 现有功能的变更
- **弃用** - 即将移除的功能
- **移除** - 已移除的功能
- **修复** - Bug 修复
- **安全** - 安全相关的修复

---

## 版本说明

本项目采用日期版本号格式（YYYY.MM.DD），每次重要更新时递增。

### 版本格式
- 主版本号：重大变更（如翻译规范重大调整）
- 次版本号：新增 SKILL 翻译
- 修订号：文档更新、翻译修正等

---

## 链接

- [Keep a Changelog](https://keepachangelog.com/zh-CN/1.0.0/)
- [语义化版本](https://semver.org/lang/zh-CN/)
