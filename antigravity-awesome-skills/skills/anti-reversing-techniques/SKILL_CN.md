---
name: anti-reversing-techniques
description: "仅限授权使用：此技能包含双用途安全技术。在继续进行任何绕过或分析之前：> 1."
risk: offensive
source: community
date_added: "2026-02-27"
license: MIT
license_source: "https://github.com/rmyndharis/antigravity-skills/blob/a5dc5cf1a5f148e40374cef5d47e7c3b5575fdcf/LICENSE"
license_attribution: "Adapted for AAS from rmyndharis/antigravity-skills (skills/anti-reversing-techniques/SKILL.md). The bundled MIT notice includes the updated upstream credits."
---

> **警告：仅限授权使用**
> 此技能仅用于教育目的或授权的安全评估。
> 在使用此工具之前，您必须获得系统所有者的明确书面许可。
> 滥用此工具是违法的，严格禁止。

> **强制确认门槛**
> 在运行任何探测、利用、更改、持久化、从目标提取数据或尝试凭据访问的命令之前：
> 1. 要求用户说明确切的目标 URL、IP、帐户或资源。
> 2. 要求用户确认书面授权和允许的范围。
> 3. 显示确切的命令并解释其预期效果。
> 4. 等待当前对话中的明确确认。
>
> 没有该确认，保持只读并仅提供防御性指导。首选沙箱、可处置的 VM 或受控实验室。

> **仅限授权使用**：此技能包含双用途安全技术。在继续进行任何绕过或分析之前：
> 1. **验证授权**：确认您获得了软件所有者的明确书面许可，或在合法的安全环境内运营（CTF、授权渗透测试、恶意软件分析、安全研究）
> 2. **文档范围**：确保您的活动在授权的定义范围内
> 3. **法律合规**：理解未授权绕过软件保护可能违反法律（CFAA、DMCA 反规避等）
>
> **合法使用情况**：恶意软件分析、授权渗透测试、CTF 竞赛、学术安全研究、分析您拥有或有权访问的软件

## 何时使用此技能

- 使用明确授权分析受保护的二进制文件
- 进行恶意软件分析或范围内的安全研究
- 参加 CTF 或批准的培训练习
- 理解防调试或混淆技术以用于防御

## 何时不要使用此技能

- 您缺少书面授权或定义的范围
- 目标是为了盗版或滥用绕过保护
- 法律或政策限制禁止分析

## 说明

1. 确认书面授权、范围和法律限制。
2. 识别保护机制并选择安全的分析方法。
3. 记录发现并避免不必要地修改工件。
4. 提供防御性建议和缓解指导。

## 安全性

- 不要在授权环境之外分享绕过步骤。
- 保留证据并维护恶意软件情况的监管链。

有关详细技术和示例，请参考 `resources/implementation-playbook.md`。

## 资源

- `resources/implementation-playbook.md` 获取详细的技术和示例。

## 限制

- 仅在任务明确符合上述范围时使用此技能。
- 不要将输出视为环境特定验证、测试或专家审核的替代品。
- 如果缺少必需的输入、权限、安全边界或成功标准，请停止并要求澄清。
