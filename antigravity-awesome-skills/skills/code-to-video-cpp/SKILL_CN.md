---
name: "code-to-video-cpp"
description: "查找 C++ 3D Styles 配方或可运行示例。指导创作、动画制作、渲染和审看原创 C++ 影片，涵盖性能、摄影机、灯光、声音和镜头修改。"
risk: "critical"
source: "https://github.com/petergpt/cpp-3d-styles/blob/839fc738a85513fc7bd14fb36076029e3d6ac89f/skills/code-to-video-cpp/SKILL.md"
source_repo: "petergpt/cpp-3d-styles"
source_type: "community"
date_added: "2026-12-13"
license: "MIT"
license_source: "https://github.com/petergpt/cpp-3d-styles/blob/839fc738a85513fc7bd14fb36076029e3d6ac89f/LICENSE"
---

# 代码转视频（C++）

## 适用场景

查找 C++ 3D Styles 配方或可运行示例。指导创作、动画制作、渲染和审看原创 C++ 影片，涵盖性能、摄影机、灯光、声音和镜头修改。

## 限制

于 2026-12-13 根据[上游指南](https://github.com/petergpt/cpp-3d-styles/blob/839fc738a85513fc7bd14fb36076029e3d6ac89f/skills/code-to-video-cpp/SKILL.md)改编。相对文件路径以[其源目录](https://github.com/petergpt/cpp-3d-styles/tree/839fc738a85513fc7bd14fb36076029e3d6ac89f/skills/code-to-video-cpp)为基准解析。使用前先检查该检出目录中的工具。安装、数据传输、费用和发布应分别确认。机密保留在本地，并保留原件。

## 查找视觉风格

在此技能文件夹中运行 `python3 scripts/styles.py`，使用下列一条命令。请求得到回答后立即停止。不要打开目录、查看器、媒体或其他指南。

- **编号、准确名称或查看器链接** → 用 `show 503` 查看单个配方。如果用户已粘贴配方，直接使用。
- **描述** → 用 `find "rain soaked neon reflections"` 查找最多三个匹配项。搜索材质、光线或运动；不要把新剧情写进查询。需要克制效果时添加 `--simple`。只用 `show` 阅读选中的配方。
- **改编** → `code 503` 会指出入口及应保留或更改的内容。用 `extract 503 ./study` 提取可编辑副本。交付源代码供接手时，到此停止。编辑时先检查所指示的函数。
- **查看运动** → `sample 503 ./reference.mp4`。完整包包含所有片段。关于其他选项、筛选和构建，请参阅[风格命令](https://github.com/petergpt/cpp-3d-styles/blob/839fc738a85513fc7bd14fb36076029e3d6ac89f/skills/code-to-video-cpp/references/atlas.md)。

替换为选定的 ID。将技法用于新主题，同时保留用户的故事和时长安排。

## 制作或修改影片

遵循[制作与独立审看流程](https://github.com/petergpt/cpp-3d-styles/blob/839fc738a85513fc7bd14fb36076029e3d6ac89f/skills/code-to-video-cpp/references/filmmaking.md)。从用户要求的阶段开始。先验证最难实现的节拍在动态画面中的效果，保留已批准的成果，并验证最终编码。使用可用工具分别检查画面和声音。报告任何未验证的审看内容。

## 示例

查找一个雨水反光配方，检查其着色器入口点，然后为原创的有轨电车站场景测试一段三秒的平移镜头。
