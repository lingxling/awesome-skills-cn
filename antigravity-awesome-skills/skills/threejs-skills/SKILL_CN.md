---
name: threejs-skills
description: "使用 Three.js 创建三维场景、交互体验和视觉效果。适用于用户请求三维图形、WebGL 体验、三维可视化、动画或交互式三维元素时。"
risk: safe
source: "https://github.com/CloudAI-X/threejs-skills"
date_added: "2026-02-27"
license: MIT
license_source: "https://github.com/sickn33/agentic-awesome-skills/blob/5ac9d8b9b72d60884a52d208ced94a6e352ce89b/LICENSE"
license_attribution: "Replacement submitted by Krishna-Modi12 in PR #78. Keep the MIT notice in LICENSE. The earlier CloudAI-X directory entry and later updates, including PR #408, have separate terms."
---

# Three.js 技能

遵循 Three.js 最佳实践，系统地创建高质量的三维场景和交互体验。

## 详细指南

使用本技能前，请阅读[详细指南](references/detailed-guide.md)。其中保留了完整的操作流程和参考资料，必须遵守安全要求、先决条件和验证要求。处理专项任务时可按需阅读相关章节，执行完整流程时请通读指南。

## 适用场景
- 需要三维可视化或图形，例如“创建三维模型”“以三维形式展示”。
- 希望进行三维交互，例如“旋转的立方体”“可探索的场景”。
- 需要基于 WebGL 或画布进行渲染。
- 要求制作动画、粒子或视觉特效。
- 提到 Three.js、WebGL 或三维渲染。
- 希望在三维空间中展示数据。

## 示例流程

用户希望“创建一个随鼠标移动而响应的交互式三维球体”。

1. **设置**。导入 Three.js，创建场景、相机和渲染器。
2. **几何体**。使用 `SphereGeometry(1, 32, 32)` 创建光滑的球体。
3. **材质**。使用 `MeshStandardMaterial` 获得逼真的外观。
4. **光照**。添加环境光和平行光。
5. **交互**。跟踪鼠标位置并调整相机。
6. **动画**。旋转球体并持续渲染。
7. **响应式布局**。添加窗口大小变化的处理函数。
8. **结果**。得到一个运行流畅、可交互的三维球体。✓

## 限制
- 仅在任务明确符合上述范围时使用此技能。
- 输出不能替代针对具体环境的验证、测试或专家审查。
- 如果缺少必要的输入、权限、安全边界或成功标准，请暂停并要求澄清。
