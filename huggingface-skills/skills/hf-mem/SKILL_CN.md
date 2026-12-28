---
name: hf-mem
description: 无需下载 Hugging Face 模型即可估算运行所需显存，包括权重、KV 缓存和推理开销。适合判断指定 GPU 能否容纳模型、可用的最长上下文，以及如何选择 GGUF 量化版本。
license: mit
---

# hf-mem

```bash
uvx hf-mem <model> -o json [options]
```

`<model>` 可以是 Hub ID（`org/name` 或 `org/name@revision`）、Hub 网址或本地路径。可用 `org/name-GGUF:Q4_K_M` 指定 GGUF 量化版本。

## 选项

- `--gpu-memory 24` 表示每张 GPU 有 24 GiB 显存，`8x80` 表示 8 张各有 80 GiB 显存的 GPU。指定后结果将包含 `fit`。
- `--max-model-len N` 指定上下文长度。默认使用模型支持的最大值，这部分可能占据大部分显存。
- `--batch-size N` 指定并发序列数，默认为 1。
- `--kv-cache-dtype fp8` 指定 KV 缓存类型。Safetensors 使用 vLLM 的类型名称，GGUF 使用 llama.cpp 的缓存类型，如 `q8_0`。
- `--file <file or variant>` 和 `--format safetensors|gguf|onnx` 用于选择权重。
- 在 A100 上使用 `--max-num-batched-tokens 2048`。
- 访问受限或私有模型需要 `HF_TOKEN` 或 `--hf-token`。

## JSON 输出

大小以字节表示，除以 2³⁰ 即为 GiB。

- `total` 是一个模型副本所需的显存，等于 `weights` + `kv_cache` + `overhead`。Safetensors 按 vLLM 计算额外开销，GGUF 按 llama.cpp 计算，ONNX 无此开销。
- `offloaded` 表示引擎留在 CPU 内存中的权重。这部分不计入 `weights` 和 `total`，但需要预留相应的系统内存。
- 指定 `--gpu-memory` 时，`fit` 给出能否装下（`fits`）、所需 GPU 数（`needed`）、可容纳的最长上下文（`max_model_len`），以及这些 GPU 的所需显存（`required`）和可用显存（`usable`）。每张 GPU 都有独立开销和 KV 缓存副本，计算单卡需求时应将 `required` 除以卡数，不能用 `total` 除以卡数。
- 如果 GGUF 或 ONNX 仓库包含多个文件，返回的 `files` 列表可用于比较量化版本。用 `:TAG` 或 `--file` 选定版本后即可得到 `fit`。
- 向用户说明 `warnings` 中的警告。错误消息会给出修复办法。
