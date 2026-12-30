---
name: threejs-interaction
description: "介绍 Three.js 中的射线检测、控制器、鼠标和触控输入以及对象选择。适用于处理用户输入、检测点击、添加相机控制或创建交互式三维体验。"
risk: critical
source: community
date_added: "2026-03-06"
license: MIT
license_source: "https://github.com/cloudai-x/threejs-skills/blob/b1c623076c661fc9b03dac19292e825a5d106823/README.md"
license_attribution: "Adapted for AAS from cloudai-x/threejs-skills. The bundled notice is from the upstream LICENSE at 0e181866f095b5f06d005133876e926515390d95."
---

# Three.js 交互

## 详细指南

使用本技能前，请阅读[详细指南](references/detailed-guide.md)。其中保留了完整的操作流程和参考资料，必须遵守安全要求、先决条件和验证要求。处理专项任务时可按需阅读相关章节，执行完整流程时请通读指南。

## 适用场景
- 需要在 Three.js 场景中实现用户交互。
- 任务涉及射线检测、对象拾取、指针事件、触控输入或相机控制。
- 需要让用户与三维画面互动。

## 示例

```text
根据画布的边界矩形实现指针选择功能，测试调整大小和滚动后的表现，并提供键盘选择方式。组件卸载时移除监听器并释放控制器，验证能否正确拾取嵌套网格。
```

## 限制
- 仅在任务明确符合上述范围时使用此技能。
- 输出不能替代针对具体环境的验证、测试或专家审查。
- 如果缺少必要的输入、权限、安全边界或成功标准，请暂停并要求澄清。
