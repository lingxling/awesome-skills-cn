---
name: "threejs-materials-lighting"
description: "为 Three.js r187 场景设置光照和着色，涵盖标准材质、物理材质、不受光照影响的材质、光源、阴影、HDR 环境光和色调映射。"
risk: "critical"
source: "https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/38c4a0267b7fc7e454a53186992ba30d209f04ac/skills/web-engines/threejs-materials-lighting/SKILL.md"
source_repo: "gamedev-skills/awesome-gamedev-agent-skills"
source_type: "community"
date_added: "2026-12-13"
license: "Apache-2.0"
license_source: "https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/38c4a0267b7fc7e454a53186992ba30d209f04ac/LICENSE"
---

# Three.js 材质与光照

## 限制

本文于 2026-12-13 改编自[上游指南](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/38c4a0267b7fc7e454a53186992ba30d209f04ac/skills/web-engines/threejs-materials-lighting/SKILL.md)。请以[原始目录](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/38c4a0267b7fc7e454a53186992ba30d209f04ac/skills/web-engines/threejs-materials-lighting)为基准解析相对路径。先审查该版本仓库中的工具，再使用它们。安装、数据传输、付费和发布操作需分别确认。机密信息应留在本地，并保留原始文件。使用与项目一致的引擎版本。集成前先测试最小可玩示例。

通过合适的材质、布光、阴影和基于图像的照明（IBL），让 Three.js 中的物体表面呈现预期效果。示例针对 **r187**。从 r155 开始，光照改用基于物理的计算方式，因此直接沿用旧教程的光照强度会使画面过暗。

## 适用场景

- 网格渲染出来一片黑或缺乏立体感，需要选择材质、添加光源和阴影，或设置环境反射（IBL）。
- 代码创建了 `MeshStandardMaterial`、`DirectionalLight` 等对象，或设置了 `renderer.shadowMap.enabled`、`scene.environment` 或 `renderer.toneMapping`。
- 渲染器、相机和主循环请参阅 `threejs-scene-setup`，模型加载请参阅 `threejs-gltf-loading`。自定义 GLSL 和节点着色器的技术请参阅 `shader-programming`。

## 工作流程

1. **先排除几何体问题。** 把材质换成 `MeshNormalMaterial`。如果网格仍不可见，应排查相机、缩放或加载问题，可暂时排除光照因素。
2. **默认使用 `MeshStandardMaterial`。** 它会响应灯光和 `scene.environment`，与 glTF 的 PBR 模型一致。仅在需要透明涂层、透射或织物光泽时使用 `MeshPhysicalMaterial`。不受光照影响的界面元素、精灵和纯色表面使用 `MeshBasicMaterial`。
3. **为场景布光。** 选用环境贴图或半球光补光，再加一盏平行光作为主光源。主光强度可从 2 到 3 左右开始调整。
4. **在三处启用阴影。** 分别配置渲染器、光源以及每个网格的 `castShadow` / `receiveShadow`。然后调整光源的阴影相机，使其覆盖游戏区域。
5. **把颜色纹理标记为 sRGB**，法线、粗糙度、金属度等数据贴图保持线性。
6. **统一选定一条色调映射曲线**，所有后期处理链都以 `OutputPass` 收尾。
7. 按照[验证步骤](references/guide.md#verify)进行**验证**。

## 实现模式

### 1. 主光和补光下的 PBR 材质

```js
import * as THREE from 'three';

const material = new THREE.MeshStandardMaterial({
  color: 0xcc4444,
  roughness: 0.5, // 0 = mirror, 1 = matte
  metalness: 0.0, // 0 = plastic, wood, skin; 1 = bare metal
});
scene.add(new THREE.Mesh(new THREE.SphereGeometry(1, 32, 16), material));

scene.add(new THREE.HemisphereLight(0xbbddff, 0x443322, 1.0)); // sky, ground, intensity
const key = new THREE.DirectionalLight(0xffffff, 2.5);
key.position.set(5, 10, 7);
scene.add(key);
```

### 2. 带颜色纹理且不受光照影响的材质

```js
const tex = new THREE.TextureLoader().load('assets/logo.png');
tex.colorSpace = THREE.SRGBColorSpace; // colour maps are sRGB
const logo = new THREE.MeshBasicMaterial({ map: tex, transparent: true }); // ignores lights
```

## 继续操作

执行剩余步骤前，请先阅读[本地指南](references/guide.md)。

验证 · 常见陷阱 · 参考资料
