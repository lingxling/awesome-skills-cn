---
name: remotion-render
description: "导出 Remotion 视频。"
version: 4.0.526
source_repo: remotion-dev/skills
source_type: official
source: remotion-dev
date_added: '2026-09-21'
risk: unknown
license: NOASSERTION
license_source: "https://github.com/remotion-dev/skills/blob/bbb139d5ba3709b1ffeb27184e9579c681230a08/skills/remotion-render/SKILL.md"
license_attribution: "The source is remotion-dev/skills. Upstream issue #31 requests license clarification. Verify redistribution rights for this guide and the bundled files separately from video creation rights."
---

## 适用场景
- 将现有的 Remotion 合成导出为视频文件。先核对合成 ID、输出路径和编码选项。

## 常规渲染方法

使用以下命令渲染视频。

```
npx remotion render
```

完整选项列表见 https://www.remotion.dev/docs/cli/render.md

使用以下命令渲染静帧。

```
npx remotion still
```

完整选项列表见 https://www.remotion.dev/docs/cli/still.md

## 透明背景视频

支持 Alpha 通道的编解码器和像素格式设置见[透明背景视频](transparent-videos.md)。渲染前确认合成 ID、帧范围、输出路径和已安装的 CLI 版本。将结果另存为新文件，检查实际帧、时长和音频，并在对比鲜明的背景上检查 Alpha 通道。仅凭命令成功退出无法确认画面正确。

## 示例

> 按现有帧率导出最终合成，保留昨天的文件。

确认目标合成，检查时长和帧率，并选择新的输出路径。渲染完成后，核实编码后的视频尺寸、时长以及首尾两帧。

## 限制

- 此技能引自上游。执行前请核实凭据、权限和安全边界。
- 不能替代针对具体环境的验证、测试或维护者审查。
