---
name: "threejs-scene-setup"
description: "搭建和调试原生 Three.js r187 游戏或三维场景，包括导入映射、Scene、PerspectiveCamera、WebGLRenderer、配合 Timer 的 setAnimationLoop、尺寸调整、OrbitControls 和 WebGPURenderer。"
risk: "critical"
source: "https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/38c4a0267b7fc7e454a53186992ba30d209f04ac/skills/web-engines/threejs-scene-setup/SKILL.md"
source_repo: "gamedev-skills/awesome-gamedev-agent-skills"
source_type: "community"
date_added: "2026-12-13"
license: "Apache-2.0"
license_source: "https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/38c4a0267b7fc7e454a53186992ba30d209f04ac/LICENSE"
---

# Three.js 场景搭建

## 限制

本文于 2026-12-13 改编自[上游指南](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/38c4a0267b7fc7e454a53186992ba30d209f04ac/skills/web-engines/threejs-scene-setup/SKILL.md)。请以[原始目录](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/38c4a0267b7fc7e454a53186992ba30d209f04ac/skills/web-engines/threejs-scene-setup)为基准解析相对路径。先审查该版本仓库中的工具，再使用它们。安装、数据传输、付费和发布操作需分别确认。机密信息应留在本地，并保留原始文件。使用与项目一致的引擎版本。集成前先测试最小可玩示例。

搭建 Three.js 游戏所需的基础结构，包括模块加载、场景、相机、渲染器、统一渲染循环、尺寸变化处理和分辨率预算。示例针对 **r187**。先查看已安装的 `three` 版本，因为各版本的扩展模块、默认值和弃用项都可能变化。

## 适用场景

- 初始化 Three.js 场景、修复黑屏或空白画布、让画布适应窗口变化、设置渲染循环、添加 `OrbitControls`，或在 `WebGLRenderer` 和 `WebGPURenderer` 之间选择。
- `package.json` 依赖 `three`，或代码使用 `import * as THREE from 'three'`。
- 模型和动画请参阅 `threejs-gltf-loading`，表面外观、光照和阴影请参阅 `threejs-materials-lighting`。React Three Fiber（`@react-three/fiber`）组件由 `<Canvas>` 管理渲染器和循环，不适用本流程。二维项目使用 `pixijs-rendering` 或 Phaser。

## 工作流程

1. **查看 `package.json` 或导入映射中 `three` 的版本。** 除非用户要求升级，否则沿用项目当前版本。
2. 通过打包工具或导入映射**解析 `three` 和 `three/addons/`**。扩展模块位于 `three/addons/...` 下。
3. **创建场景、相机和渲染器**，让相机从原点向后移动，并限制像素比上限（参见模式 2）。
4. **先用不受光照影响的网格验证渲染管线**（`MeshNormalMaterial`）。确认正常后再换成受光照影响的材质并添加光源。
5. **通过 `renderer.setAnimationLoop` 统一驱动更新**，配合 `Timer` 使用，并限制每帧时间增量。用普通对象保存游戏状态，每帧将状态复制到网格上。这样网格只负责显示，无需 GPU 也能保存和测试游戏状态。
6. **处理尺寸变化**，更新宽高比、投影矩阵和渲染器尺寸。开发时添加 `OrbitControls`。
7. 按照[验证步骤](references/guide.md#verify)进行**验证**。

## 实现模式

### 1. 导入映射（不使用打包工具）

```html
<canvas id="c"></canvas>
<script type="importmap">
{
  "imports": {
    "three": "https://cdn.jsdelivr.net/npm/three@0.187.0/build/three.module.js",
    "three/addons/": "https://cdn.jsdelivr.net/npm/three@0.187.0/examples/jsm/"
  }
}
</script>
<script type="module" src="./main.js"></script>
```

使用 Vite 或 webpack 时，执行 `npm i three` 后即可解析相同的导入语句，无需导入映射。

## 继续操作

执行剩余步骤前，请先阅读[本地指南](references/guide.md)。

验证 · 常见陷阱 · 参考资料
