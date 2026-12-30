---
name: "threejs-gltf-loading"
description: "将 glTF/GLB 模型载入 Three.js r187 并播放动画，涵盖 GLTFLoader、DRACO、Meshopt 和 KTX2 解码器、AnimationMixer 交叉淡化及 SkeletonUtils 克隆。"
risk: "critical"
source: "https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/38c4a0267b7fc7e454a53186992ba30d209f04ac/skills/web-engines/threejs-gltf-loading/SKILL.md"
source_repo: "gamedev-skills/awesome-gamedev-agent-skills"
source_type: "community"
date_added: "2026-12-13"
license: "Apache-2.0"
license_source: "https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/38c4a0267b7fc7e454a53186992ba30d209f04ac/LICENSE"
---

# Three.js 加载 glTF 模型

## 限制

本文于 2026-12-13 改编自[上游指南](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/blob/38c4a0267b7fc7e454a53186992ba30d209f04ac/skills/web-engines/threejs-gltf-loading/SKILL.md)。请以[原始目录](https://github.com/gamedev-skills/awesome-gamedev-agent-skills/tree/38c4a0267b7fc7e454a53186992ba30d209f04ac/skills/web-engines/threejs-gltf-loading)为基准解析相对路径。先审查该版本仓库中的工具，再使用它们。安装、数据传输、付费和发布操作需分别确认。机密信息应留在本地，并保留原始文件。使用与项目一致的引擎版本。集成前先测试最小可玩示例。

加载 `.gltf` / `.glb` 模型，包括压缩几何体（DRACO、Meshopt）和纹理（KTX2），并播放其中的动画片段。下文的模式针对 **r187**。已有项目应保留锁定的版本，除非用户要求升级。运行时优先使用 glTF 格式。OBJ 缺少场景图和动画，FBX 在浏览器中的解析开销较大。

## 适用场景

- 导入模型或角色、检查节点层级、播放或混合动画片段、批量生成带动画的敌人，或排查模型没有显示的问题。
- 文件为 `.gltf` / `.glb`，或代码从 `three/addons/loaders/...` 导入 `GLTFLoader`、`DRACOLoader` 或 `KTX2Loader`。
- 渲染器、相机和主循环请参阅 `threejs-scene-setup`，模型光照和材质请参阅 `threejs-materials-lighting`。本技能不涵盖数字内容创作工具中的建模和导出设置。

## 工作流程

1. 如果有 `gltf-transform`，请**先检查文件再编写加载代码**。运行 `npx @gltf-transform/cli inspect model.glb` 可列出网格、扩展（例如 `KHR_draco_mesh_compression`、`EXT_meshopt_compression`、`KHR_texture_basisu`）、动画片段和纹理尺寸。每个列出的压缩扩展都要配上对应的解码器。
2. **使用 `GLTFLoader` 加载**，在异步代码中调用 `loadAsync`。返回结果包含根对象 `gltf.scene`（类型为 `Object3D`）和动画列表 `gltf.animations`（类型为 `AnimationClip[]`）。
3. **添加 `gltf.scene`，调整构图让模型入镜。** glTF 以米为单位。输出对象名称和包围盒，以便找到代码要控制的部件。
4. **为每个带动画的根节点建立一个 `AnimationMixer`**。通过 `mixer.clipAction(clip)` 取得动作，每帧调用 `mixer.update(seconds)`。
5. **为第一步找到的扩展接入解码器。** 从 r185 开始，`DRACOLoader` 和 `KTX2Loader` 无需指定路径即可找到随附的解码器文件。
6. 按照[验证步骤](references/guide.md#verify)进行**验证**。

## 实现模式

### 1. 加载模型并调整构图

```js
import * as THREE from 'three';
import { GLTFLoader } from 'three/addons/loaders/GLTFLoader.js';

const gltf = await new GLTFLoader().loadAsync('assets/robot.glb');
const root = gltf.scene;
scene.add(root);

const box = new THREE.Box3().setFromObject(root);
console.log('size (m):', box.getSize(new THREE.Vector3()).toArray());
console.log('clips:', gltf.animations.map((c) => c.name));
```

### 2. 播放动画片段

```js
const timer = new THREE.Timer();            // THREE.Clock is deprecated since r183
const mixer = new THREE.AnimationMixer(gltf.scene);
const run = THREE.AnimationClip.findByName(gltf.animations, 'Run') ?? gltf.animations[0];
mixer.clipAction(run).play();

renderer.setAnimationLoop(() => {
  timer.update();
  mixer.update(timer.getDelta());           // seconds, not milliseconds
  renderer.render(scene, camera);
});
```

## 继续操作

执行剩余步骤前，请先阅读[本地指南](references/guide.md)。

验证 · 常见陷阱 · 参考资料
