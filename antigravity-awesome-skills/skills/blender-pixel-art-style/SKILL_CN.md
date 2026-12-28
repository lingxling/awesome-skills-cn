---
name: "blender-pixel-art-style"
description: "为 Blender 中用于像素渲染、低分辨率纹理或类似 HD-2D 效果的资产设计像素风格并控制纹素尺度。"
risk: "safe"
source: "https://github.com/arjun988/blender-skills/blob/7b6c2b12b00c9774d4e504f785db32ce9761f250/.claude/skills/pixel-art-style/SKILL.md"
source_repo: "arjun988/blender-skills"
source_type: "community"
date_added: "2026-12-13"
license: "MIT"
license_source: "https://github.com/arjun988/blender-skills/blob/7b6c2b12b00c9774d4e504f785db32ce9761f250/LICENSE"
---

# 像素艺术风格

## 适用场景

为 Blender 中用于像素渲染、低分辨率纹理或类似 HD-2D 效果的资产设计像素风格并控制纹素尺度。

## 使用限制

本指南于 2026 年 12 月 13 日改编自[上游指南](https://github.com/arjun988/blender-skills/blob/7b6c2b12b00c9774d4e504f785db32ce9761f250/.claude/skills/pixel-art-style/SKILL.md)。请以[原始目录](https://github.com/arjun988/blender-skills/tree/7b6c2b12b00c9774d4e504f785db32ce9761f250/.claude/skills/pixel-art-style)为基准解析相对路径。在场景副本上操作，编辑前检查 Blender 版本和可用的 MCP 操作。

统一纹素规格，保持像素清晰，限制配色。

## 设计原则
1. 明确目标纹素大小与纹理分辨率
2. 有意识地采用最近邻过滤
3. 限制调色板中的颜色数量
4. 避免使用容易闪烁的狭长三角形
5. 采用正交投影或固定角度有助于看清形体

## 参考指南
| 主题 | 参考资料 |
|-------|-----------|
| 纹素规则 | [`references/texel-rules.md`](https://github.com/arjun988/blender-skills/blob/7b6c2b12b00c9774d4e504f785db32ce9761f250/.claude/skills/pixel-art-style/references/texel-rules.md) |

## 示例

用最近邻采样将砖块纹理贴到墙面上。让镜头横移，检查纹素密度是否均匀。
