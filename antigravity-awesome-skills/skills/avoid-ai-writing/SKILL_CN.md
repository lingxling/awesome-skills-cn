---
name: avoid-ai-writing
description: "审计和重写内容，移除 21 类 AI 写作模式，并包含 43 条替换表"
risk: none
source: https://github.com/conorbronsdon/avoid-ai-writing
date_added: "2026-03-06"
license: MIT
license_source: "https://github.com/sickn33/agentic-awesome-skills/blob/9f704fe7240c7f21037b3155493d3e0f21f50bc4/LICENSE"
license_attribution: "Guide submitted by conorbronsdon in PR #212. This scope excludes the separate project or service. Retain LICENSE for the original contribution. Later AAS additions and third-party material have separate terms."
---

# 避免 AI 写作——审计和重写

检测并修复使文本听起来像机器生成的 AI 写作模式（"AI 腔"）。涵盖 21 种模式类别，包含 43 条词组/短语替换表，将每个标记的术语映射到特定的更简洁的替代品。

## 何时使用此技能

- 被要求"移除 AI 腔"、"清理 AI 写作"或"使这听起来不像 AI"时
- 在使用 AI 起草内容后和发布前
- 编辑任何听起来像是生成而非编写的文本时
- 审计文档、博客文章、营销文案或内部通讯中是否有 AI 痕迹时

## 它检测什么

**21 种模式类别：** 格式问题（长破折号、加粗过度使用、emoji 标题、项目符号过重的部分）、句子结构问题（修饰措辞、空洞的加强语、三法则）、词组/短语替换（43 条条目，如 leverage→use、utilize→use、robust→reliable）、模板短语、过渡短语、结构问题、意义膨胀、省略系动词、同义词循环、模糊归因、填充短语、通用结论、聊天机器人工件、著名人物名字打头、肤浅的 -ing 分析、宣传语言、公式化的挑战、错误的范围、内联标题列表、标题大小写标题和截断免责声明。

## 示例

**提示：**
```
审计这段以检查 AI 写作模式：

"在当今迅速发展的 AI 格局中，开发者正在踏上一段关键旅程，以利用尖端工具来简化他们的工作流程。此外，这些强大的解决方案证明了行业致力于促进无缝体验的承诺。"
```

**输出：** 该技能返回四个部分：
1. **发现的问题** — 每个 AI 腔引用（格局、踏上、关键、利用、尖端、简化、强大、证明、促进、无缝、此外、在当今迅速发展的...）
2. **重写版本** — "开发者开始使用更新的 AI 工具来简化他们的工作。这些工具可靠，它们使开发变得不那么痛苦。"
3. **什么改变了** — 编辑摘要
4. **第二遍审计** — 重新阅读重写以捕捉任何幸存的痕迹

## 限制

- 不检测 AI 生成的代码，仅检测散文
- 模式匹配是基于指南的，而非绝对的——某些标记的词在上下文中是正确的
- 替换表建议替代方案，但最佳选择取决于上下文
- 无法验证事实主张或找到真实的引文来替换模糊的归因
