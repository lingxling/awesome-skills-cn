---
name: threejs-loaders
description: "介绍 Three.js 加载 GLTF、纹理、图像和模型的方式以及异步处理模式。适用于加载三维模型、纹理、HDR 环境或管理加载进度。"
risk: critical
source: community
date_added: "2026-03-06"
license: MIT
license_source: "https://github.com/cloudai-x/threejs-skills/blob/b1c623076c661fc9b03dac19292e825a5d106823/README.md"
license_attribution: "Adapted for AAS from cloudai-x/threejs-skills. The bundled notice is from the upstream LICENSE at 0e181866f095b5f06d005133876e926515390d95."
---

# Three.js 资源加载器

## 详细指南

使用本技能前，请阅读[详细指南](references/detailed-guide.md)。其中保留了完整的操作流程和参考资料，必须遵守安全要求、先决条件和验证要求。处理专项任务时可按需阅读相关章节，执行完整流程时请通读指南。

## 适用场景
- 需要在 Three.js 中加载模型、纹理、HDR 素材或其他外部资源。
- 任务涉及 `GLTFLoader`、`TextureLoader`、加载进度或异步资源调度。
- 工作重点是管理场景资源，不涉及直接编写几何体或着色器。

## 限制
- 仅在任务明确符合上述范围时使用此技能。
- 输出不能替代针对具体环境的验证、测试或专家审查。
- 如果缺少必要的输入、权限、安全边界或成功标准，请暂停并要求澄清。
