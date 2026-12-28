---
name: hf-cli
description: "需要终端。使用 Hugging Face Hub 命令行工具 `hf` 下载、上传和管理模型、数据集、Spaces、存储桶、仓库、作业、论文、合集、讨论、Webhook 和推理端点。当用户提到 hf、Hugging Face 或 huggingface-cli，或需要使用 Hub 的存储或算力来处理检查点、数据、智能体轨迹、训练或推理时使用。没有终端，或 Python 代码仅使用 Hugging Face 库且不涉及 Hub 操作时，请跳过本技能。"
compatibility: 需要可以安装并运行 `hf` 命令行工具的终端。
---

本指南基于 `huggingface_hub v2.8.0` 生成。`hf` 取代了已弃用的 `huggingface-cli`。安装命令为 `curl -LsSf https://hf.co/cli/install.sh | bash -s`。

## 命令

这里只列出命令名称。首次使用某条命令前，先运行 `hf <command> --help` 查看参数、选项和示例。不要猜测选项。

- `hf auth` — 管理登录、退出等认证操作，子命令包括 `list (ls)`, `login`, `logout`, `revoke`, `switch`, `token`, `whoami`
- `hf billing` — 管理 Hub 账单，子命令包括 `credits info`, `credits purchase-link`
- `hf buckets` — 操作存储桶，子命令包括 `cp`, `create`, `delete`, `info`, `list (ls)`, `move`, `remove (rm)`, `settings`, `sync`
- `hf cache` — 管理本地缓存目录，子命令包括 `list (ls)`, `prune`, `rm`, `verify`
- `hf collections` — 管理 Hub 合集，子命令包括 `add-item`, `create`, `delete`, `delete-item`, `info`, `list (ls)`, `update`, `update-item`
- `hf cp SRC [DST]` — 在本地路径、仓库和存储桶之间复制文件
- `hf datasets` — 操作 Hub 数据集，子命令包括 `card`, `info`, `leaderboard`, `list (ls)`, `parquet`, `sql`
- `hf discussions` — 管理 Hub 讨论和拉取请求，子命令包括 `close`, `comment`, `create`, `diff`, `edit`, `info`, `list (ls)`, `merge`, `rename`, `reopen`
- `hf download REPO_ID [FILENAMES]` — 从 Hub 下载文件
- `hf endpoints` — 管理 Hugging Face 推理端点，子命令包括 `catalog deploy`, `catalog list (ls)`, `delete`, `deploy`, `describe`, `hardware`, `list (ls)`, `pause`, `resume`, `scale-to-zero`, `update`
- `hf env` — 显示环境信息
- `hf extensions (ext)` — 管理 hf 命令行扩展，子命令包括 `exec`, `install`, `list (ls)`, `remove (rm)`, `search`, `update`
- `hf jobs` — 在 Hub 上运行和管理作业，子命令包括 `cancel`, `expose`, `hardware`, `inspect`, `labels`, `list (ls, ps)`, `logs`, `rerun`, `run`, `scheduled delete`, `scheduled inspect`, `scheduled labels`, `scheduled list (ls, ps)`, `scheduled reschedule`, `scheduled resume`, `scheduled run`, `scheduled suspend`, `scheduled trigger`, `scheduled uv run`, `ssh`, `stats`, `uv run`, `wait`
- `hf models` — 操作 Hub 模型，子命令包括 `card`, `info`, `list (ls)`
- `hf papers` — 查阅 Hub 论文，子命令包括 `info`, `list (ls)`, `read`, `search`
- `hf repos` — 管理 Hub 仓库，子命令包括 `branch create`, `branch delete`, `cp`, `create`, `delete`, `delete-files`, `duplicate`, `list (ls)`, `move`, `settings`, `tag create`, `tag delete`, `tag list (ls)`
- `hf resource-groups` — 管理 Hub 组织的资源组，子命令包括 `assign`, `create`, `delete`, `info`, `list (ls)`, `unassign`, `update`
- `hf sandbox` — 运行和管理 Hugging Face Jobs 实验性沙箱（用 `hf jobs ls --label hf-sandbox=1` 列出沙箱），子命令包括 `cp`, `create`, `exec`, `kill`, `pool create`, `pool delete (rm)`, `pool ls (list)`, `process kill`, `process ls (list)`, `spawn`
- `hf skills` — 管理 AI 助手技能，子命令包括 `add`, `list (ls)`, `preview`, `update`
- `hf spaces` — 管理 Hub 上的 Spaces，子命令包括 `card`, `dev-mode`, `hardware`, `hot-reload`, `info`, `list (ls)`, `logs`, `pause`, `restart`, `search`, `secrets add`, `secrets delete`, `secrets list (ls)`, `settings`, `ssh`, `templates`, `variables add`, `variables delete`, `variables list (ls)`, `volumes delete`, `volumes list (ls)`, `volumes set`, `wait`, `zero-gpu quota`
- `hf sync [SOURCE] [DEST]` — 在本地目录与存储桶之间同步文件
- `hf update` — 将 `hf` 更新至最新版本
- `hf upload REPO_ID [LOCAL_PATH] [PATH_IN_REPO]` — 将文件或文件夹上传到 Hub
- `hf version` — 显示 hf 版本信息
- `hf webhooks` — 管理 Hub 的 Webhook，子命令包括 `create`, `delete`, `disable`, `enable`, `info`, `list (ls)`, `update`

## 常用流程

先检查登录状态。
```bash
hf auth whoami
```
未登录时，请用户运行 `hf auth login` 或设置 `HF_TOKEN`。如果需要用户创建限定权限的令牌，提供预填链接，例如 `https://huggingface.co/settings/tokens/new?displayName=my-sync&repos=bucket:user/my-bucket&repoPermissions=repo.write`。参见[全部参数](https://huggingface.co/docs/hub/security-tokens#prefill-the-new-token-form-with-a-link)。

部署静态 Space 并检查状态。
```bash
hf repos create myuser/my-space --type space --sdk static
hf upload myuser/my-space ./site --type space
hf spaces wait myuser/my-space || hf spaces logs myuser/my-space --build
```

运行 GPU 作业并检查结果。`--secrets HF_TOKEN` 会传入本地令牌。
```bash
hf jobs hardware   # 选择状态为 `available` 的硬件规格
hf jobs uv run --flavor a10g-small --timeout 2h --scheduling-timeout 10m --secrets HF_TOKEN -d --label project=my-exp train.py
hf jobs wait JOB_ID || hf jobs logs JOB_ID
```

将容器镜像推送到 Hub 注册表（`cr.hf.co`），再用于作业。此操作需要 `hf-containers` 扩展。
```bash
hf extensions install hf-containers
hf containers create myuser/my-app --private
hf containers build -t cr.hf.co/myuser/my-app:v1 .   # 也可复制已有镜像： hf containers copy python:3.12 cr.hf.co/myuser/my-app:v1
hf jobs run cr.hf.co/myuser/my-app:v1 python train.py
```

分享智能体会话轨迹。Hub 查看器可直接显示原始 `.jsonl` 和 `.json`，无需转换。
```bash
hf upload myuser/agent-sessions ./session.jsonl --type dataset --private
hf datasets ls myuser/agent-sessions
```

也可以在工作时将会话文件夹同步到存储桶。
```bash
hf buckets create myuser/agent-sessions --private
hf sync ./sessions hf://buckets/myuser/agent-sessions
```

除非用户另有要求，默认使用 `--private`。会话轨迹可能包含密钥、令牌、本地路径或私有代码，公开前务必检查并脱敏。

## 选择合适的资源

- 需要发布、共享或管理数据版本时，用基于 Git 且保留历史的仓库。检查点、日志和中间产物等需要反复更新且无需历史的文件，可用类似 S3 的存储桶（`hf buckets`、`hf sync`）。工作中快速分享或同步会话轨迹可用存储桶，批量发布轨迹用于微调、强化学习后训练或分析则适合用数据集。
- 训练、批量推理、评估和定时任务等单条命令运行至结束的场景用 `hf jobs`。需要反复执行 `exec` 和 `cp` 时，用 `hf sandbox` 创建可交互的机器，用完后终止。
- `hf jobs uv run script.py` 会按内联元数据或 `--with` 安装脚本依赖。`hf jobs run IMAGE COMMAND...` 可运行任意 Docker 镜像。
- 为相关作业（如参数扫描、重试、同一实验或应用的多次运行）设置共同标签和各自唯一的 `--name`，例如 `--label project=my-exp-123` 或 `--label app=my-app`。界面会按标签分组，也可用 `hf jobs ls --label project=my-exp-123` 列出作业。用 `hf jobs labels JOB_ID --name NAME --label project=my-exp-123` 更新已有作业，注意 `--label` 会替换全部标签。

## 查找和移动文件

- 用 `hf models ls`、`hf datasets ls`（支持 `--search`、`--filter`、`--author`、`--sort`、`--limit`）、`hf spaces search QUERY` 和 `hf papers search QUERY` 搜索。用 `hf datasets sql "SELECT ..."` 通过 DuckDB 查询远端数据集的 Parquet 文件，无需下载数据集。
- 远端文件地址格式为 `hf://[datasets/|spaces/|buckets/]namespace/name[@revision]/path`。省略前缀表示模型仓库，存储桶没有版本号。
- 用 `hf models ls REPO_ID` 列出远端文件，数据集、Spaces 和 `hf buckets ls` 用法类似。用 `hf models card REPO_ID` 查看 README，无需下载文件。
- `hf download` 把文件存入本地缓存并打印路径。传入文件名或使用 `--include`、`--exclude` 通配符按需获取。用 `--dry-run` 预查大小，用 `--local-dir` 将普通文件放入指定目录。
- `hf upload` 会按需创建仓库，上传中断后重新运行即可续传。`hf cp` 在本地、仓库和存储桶之间复制单个文件（`-` 表示标准输入或输出）。`hf sync` 在文件夹与存储桶之间进行同步。
- 若要像访问本地目录一样读取仓库或存储桶而无需先下载，可使用 [hf-mount](https://github.com/huggingface/hf-mount) 挂载。

## 输出与脚本

- 检测到 AI 智能体时，工具会使用紧凑输出。可用 `--format [agent|auto|human|json|quiet]` 强制指定格式。用 `--no-truncate` 在面向用户的表格中显示完整值。
- 将 `--json` 的输出通过管道传给 `jq` 可提取所需字段，例如 `hf models info openai-community/gpt2 --json | jq -r '.siblings[].rfilename'`。用 `-q` 每行打印一个 ID，例如 `hf jobs ls -q | xargs hf jobs wait`。
- 以 `Hint:` 开头的提示会写入标准错误，便于解析标准输出。留意这些提示，它们通常会指出下一条命令。

## 保持更新

`hf update` 更新 CLI 和本技能，`hf extensions update` 更新全部已安装的扩展，`hf --skills` 打印技能内容。
