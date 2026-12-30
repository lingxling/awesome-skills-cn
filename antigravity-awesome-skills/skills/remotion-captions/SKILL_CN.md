---
name: remotion-captions
description: "转录、显示字幕并为字幕添加动画。"
version: 4.0.526
source_repo: remotion-dev/skills
source_type: official
source: remotion-dev
date_added: '2026-09-21'
risk: critical
license: NOASSERTION
license_source: "https://github.com/remotion-dev/skills/blob/bbb139d5ba3709b1ffeb27184e9579c681230a08/skills/remotion-captions/SKILL.md"
license_attribution: "The source is remotion-dev/skills. Upstream issue #31 requests license clarification. Verify redistribution rights for this guide and the bundled files separately from video creation rights."
---

## 适用场景
- 将转录稿转换为按时间显示的屏幕字幕，或调整各组字幕在不同视频帧上的显示方式。

所有字幕都必须以 JSON 格式处理，使用以下 [`Caption`](https://www.remotion.dev/docs/captions/caption.md) 类型。

```ts
import type { Caption } from "@remotion/captions";
```

类型定义如下。

```ts
type Caption = {
  text: string;
  startMs: number;
  endMs: number;
  timestampMs: number | null;
  confidence: number | null;
  pageBreakAfter?: boolean;
};
```

## 生成字幕

如需转录视频和音频文件来生成字幕，请阅读 [transcribe-captions.md](transcribe-captions.md) 中的详细说明。

## 显示字幕

如需在视频中显示字幕，请阅读 [display-captions.md](display-captions.md) 中的详细说明。

## 导入字幕

如需从 .srt 文件导入字幕，请阅读 [import-srt-captions.md](import-srt-captions.md) 中的详细说明。

## 示例

> 下一位说话人已经说出第一个词，上一条字幕却还在屏幕上。

按实际帧率将转录稿的时间戳与合成帧对照。查看说话人交接前一帧、交接帧和后一帧，检查字幕是否重叠。

## 限制

- 此技能引自上游。执行前请核实凭据、权限和安全边界。
- 不能替代针对具体环境的验证、测试或维护者审查。
