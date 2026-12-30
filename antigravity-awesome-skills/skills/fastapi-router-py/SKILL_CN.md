---
name: fastapi-router-py
description: "按照既有模式创建 FastAPI 路由器，正确配置身份验证、响应模型和 HTTP 状态码。"
risk: critical
source: community
date_added: "2026-02-27"
license: MIT
license_source: "https://github.com/microsoft/skills/blob/a1b318068e7066d459ab041d95402851a0d1dd4a/LICENSE"
license_attribution: "Adapted for AAS from microsoft/skills (.github/skills/fastapi-router-py/SKILL.md)."
---

## 随附的上游支持文件

配套文件按相对于本技能目录的路径存放。具体来源版本、许可证、哈希值和引入时的改动见 [UPSTREAM-NOTICE.md](UPSTREAM-NOTICE.md)。

# FastAPI 路由器

按照既有模式创建 FastAPI 路由器，正确配置身份验证、响应模型和 HTTP 状态码。

## 授权要求

模板假设用 `author_id` 字段标识所有者，使用前请按实际模型调整。更新和删除操作必须检查权限。对于非公开资源，列出和获取资源时也要验证身份，并按租户和所有者过滤。最好在服务层的原子查询中完成这些检查。仅验证身份不足以确认访问权限。针对每条增删改查路由，分别测试匿名访问、其他所有者访问和跨租户访问。在替换占位符并完成集成之前，模板无法作为 Python 代码运行。

## 快速开始

从 assets/template.py 复制模板，替换以下占位符。
- `{{ResourceName}}` → 大驼峰命名的资源名称，例如 `Project`
- `{{resource_name}}` → 使用下划线连接的小写名称，例如 `project`
- `{{resource_plural}}` → 复数形式，例如 `projects`

## 身份验证模式

```python
# Optional auth - returns None if not authenticated
current_user: Optional[User] = Depends(get_current_user)

# Required auth - raises 401 if not authenticated
current_user: User = Depends(get_current_user_required)
```

## 响应模型

```python
@router.get("/items/{item_id}", response_model=Item)
async def get_item(item_id: str) -> Item:
    ...

@router.get("/items", response_model=list[Item])
async def list_items() -> list[Item]:
    ...
```

## HTTP 状态码

```python
@router.post("/items", status_code=status.HTTP_201_CREATED)
@router.delete("/items/{id}", status_code=status.HTTP_204_NO_CONTENT)
```

## 集成步骤

1. 在 `src/backend/app/routers/` 中创建路由器。
2. 在 `src/backend/app/main.py` 中挂载路由器。
3. 创建对应的 Pydantic 模型。
4. 按需创建服务层。
5. 添加前端调用 API 的函数。

## 适用场景
为 Python 项目添加 FastAPI 路由器，并为请求体、依赖项和响应定义类型时使用。

## 限制
- 仅在任务明确符合上述范围时使用此技能。
- 输出不能替代针对具体环境的验证、测试或专家审查。
- 如果缺少必要的输入、权限、安全边界或成功标准，请暂停并要求澄清。
