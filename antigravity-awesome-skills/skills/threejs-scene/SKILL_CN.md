---
name: "threejs-scene"
description: "只用代码和 Three.js 构建实时三维网站，无需模型文件。"
risk: "safe"
source: "https://github.com/Moh4696/open-3d-skills/blob/abb53d2322de84e18c644c4fb43bbddd2cb6ca7e/skills/threejs-scene/SKILL.md"
source_repo: "Moh4696/open-3d-skills"
source_type: "community"
date_added: "2026-12-13"
license: "MIT"
license_source: "https://github.com/Moh4696/open-3d-skills/blob/abb53d2322de84e18c644c4fb43bbddd2cb6ca7e/LICENSE"
---

# Three.js 场景

## 适用场景

只用代码和 Three.js 构建实时三维网站，无需模型文件。适用于建筑与地标、车辆、机械、风景和产品展示，涵盖程序化几何体（截面扫掠、旋转成型和实例化）、画布纹理、着色器补丁、基于物理的天空与太阳、柔和阴影、环境光遮蔽和泛光，还包括光照预设、相机视点与飞行动画、画质分级和一个以 60 fps 运行的起始项目。用户需要三维网站、Three.js 场景、WebGL 首屏视觉、真实场所或物体的交互式三维模型，或某个对象的“三维版”时，可使用此技能。已有的 Three.js 页面缺乏立体感、塑料感过强、出现锯齿、画面泛白或运行缓慢时也适用。

## 限制

本文于 2026-12-13 改编自[上游指南](https://github.com/Moh4696/open-3d-skills/blob/abb53d2322de84e18c644c4fb43bbddd2cb6ca7e/skills/threejs-scene/SKILL.md)。请以[原始目录](https://github.com/Moh4696/open-3d-skills/tree/abb53d2322de84e18c644c4fb43bbddd2cb6ca7e/skills/threejs-scene)为基准解析相对路径。

三维页面的真实感主要取决于光照和比例。以白宫为例，楼层高度、柱间距和檐口深度准确，再加上低角度阳光投下的长阴影，就能让人认出它。即使给每扇窗都加上窗框，也弥补不了比例问题。本技能沿用建筑师制作模型的思路，根据真实尺寸用代码搭建场景，再精心布光。

## 从起始项目开始

`assets/starter/` 是一个完整可运行的场景，展示草坪上的圆形凉亭，已接好下文介绍的各项功能。复制整个项目，保留 `env.js`、`kit.js` 和 `main.js`，用你要表现的主体替换 `scene.js` 中的示例。

```bash
cp -r assets/starter my-scene && cd my-scene
python3 -m http.server 8000 --bind 127.0.0.1      # any static server; ES modules need http://, not file://
```

| 文件 | 内容 |
| --- | --- |
| `index.html` | 固定到 Three.js r169（`three@0.169.0`）的导入映射、画布、标题、灯光按钮和加载器 |
| `main.js` | 渲染器、相机、后期处理链、画质分级、视点与飞行路径、录制钩子和帧循环 |
| `env.js` | 天空、太阳、基于图像的照明、雾、云、夜空、可混合的三种预设和阴影范围适配 |
| `kit.js` | 带种子的随机数生成器、画布纹理、实例化工具、旋转成型、圆弧和带斜接转角的截面扫掠 |
| `scene.js` | 示例主体和可复用的实现模式 |

项目直接支持 URL 参数 `?view=front|corner|low|aerial`、`?light=morning|golden|night`、`?quality=high|balanced|fast`，还可通过 `?record=1` 配合 `frame-capture` 实现精确到帧的录制。

## 工作流程

1. **编写几何体代码前先收集参考资料和尺寸。** 准备平面图、立面图、各个方向的照片以及实际尺寸（层高、开间、柱径、轴距）。用米为单位，把尺寸写成常量放在场景文件顶部。凭猜测确定建筑比例，即使细节再多，看起来也像玩具。
2. **用尺寸正确的长方体搭出大形**，从访客实际会看到的视点检查效果。此时就要修正比例，细节掩盖不了比例错误。
3. **按部件类型制作细节。** 把柱子、窗户和栏杆柱分别写成函数，再用 `Kit` 批量放置数百个实例，每种部件只需一次绘制调用。装饰线脚、路缘石、台阶和扶手以截面沿路径扫掠生成（`sweep`），圆形构件采用旋转成型。
4. **布置光照。** 从 `env.js` 中选择一个预设，再根据氛围调整曝光、太阳高度角和雾效。画面的大部分真实感来自这一步。
5. **让场景生动起来。** 加入随风摇动的树木、流水、旗帜、用实例化精灵表现的行人或车辆，以及夜间亮起的灯。通过共享的 uniform 变量（`U.uTime`、`U.uWind`、`U.uNight`）统一驱动这些效果，确保录制与光照变化保持同步。
6. **测量并检查。** 用 `site-check` 查看帧耗时和绘制调用次数，在每种光照下检查各个视点，同时在手机上测试。最后用 `frame-capture` 录制。

## 继续操作

执行剩余步骤前，请先阅读[本地指南](references/guide.md)。

关键渲染设置 · 光照 · 几何体生成模式
