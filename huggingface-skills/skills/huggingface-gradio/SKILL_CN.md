---
name: huggingface-gradio
description: 用 Python 构建 Gradio 网页界面与演示应用。在创建、修改、调试 Gradio 应用，或解答有关其功能、组件、事件监听器和布局的问题时使用。
---

# Gradio

Gradio 是用于构建交互式网页界面和机器学习演示应用的 Python 库。本技能介绍核心 API、常见用法与示例。

## 参考资料

- `references/examples.md` 展示 Gradio 核心 API 的使用示例。
- `references/api-signatures.md` 列出常用组件的 API 签名。
- `references/event-listeners.md` 列出各组件支持的事件的 API 签名。

## 指南

按需阅读以下专题指南。

- [快速入门](https://www.gradio.app/guides/quickstart)
- [Interface 类](https://www.gradio.app/guides/the-interface-class)
- [Blocks 与事件监听器](https://www.gradio.app/guides/blocks-and-event-listeners)
- [控制布局](https://www.gradio.app/guides/controlling-layout)
- [Blocks 的更多功能](https://www.gradio.app/guides/more-blocks-features)
- [自定义 CSS 和 JS](https://www.gradio.app/guides/custom-CSS-and-JS)
- [流式输出](https://www.gradio.app/guides/streaming-outputs)
- [流式输入](https://www.gradio.app/guides/streaming-inputs)
- [分享应用](https://www.gradio.app/guides/sharing-your-app)
- [自定义 HTML 组件](https://www.gradio.app/guides/custom-HTML-components)
- [工作流](https://www.gradio.app/guides/workflows)
- [服务器模式](https://www.gradio.app/guides/server-mode)
- [用 Gradio 构建 MCP 服务器](https://www.gradio.app/guides/building-mcp-server-with-gradio)
- [Python 客户端入门](https://www.gradio.app/guides/getting-started-with-the-python-client)
- [JS 客户端入门](https://www.gradio.app/guides/getting-started-with-the-js-client)

## 核心用法

**Interface**  是高级接口，用输入和输出组件包装函数。

```python
import gradio as gr

def greet(name):
    return f"Hello {name}!"

gr.Interface(fn=greet, inputs="text", outputs="text").launch()
```

**Blocks**  是底层接口，支持灵活布局，需要显式绑定事件。

```python
import gradio as gr

with gr.Blocks() as demo:
    name = gr.Textbox(label="Name")
    output = gr.Textbox(label="Greeting")
    btn = gr.Button("Greet")
    btn.click(fn=lambda n: f"Hello {n}!", inputs=name, outputs=output)

demo.launch()
```

**ChatInterface** 为聊天机器人界面提供高层封装。

```python
import gradio as gr

def respond(message, history):
    return f"You said: {message}"

gr.ChatInterface(fn=respond).launch()
```

**Workflow** 将 Hugging Face Spaces、模型、数据集和 Python 函数组合成可视化的节点工作流。`gr.Workflow` 是独立应用，请在 `gr.Blocks` 上下文之外创建。

```python
import gradio as gr

def clean(text: str) -> str:
    return text.strip().lower()

def tag(text: str) -> str:
    return f"[processed] {text}"

gr.Workflow(
    bind={"clean": clean, "tag": tag},
    edges=[("clean", "tag")],
).launch()
```

工作流图默认保存在脚本旁的 `workflow.json` 中，也可以通过 `graph=` 指定路径。可以用程序直接编写或修改该文件。图中的 `references`（输入）、`operators`（处理步骤）和 `subjects`（输出）通过 `edges` 连接。端口类型包括 `image`、`audio`、`video`、`text`、`number`、`boolean`、`gallery`、`file`、`json`、`model3d` 和 `any`。算子的 `kind` 有以下四种取值。

- `"space"` 表示 Gradio Space，需指定 `space_id` 和 `endpoint`。
- `"model"` 通过 Inference Providers 调用 Hugging Face 模型，需指定 `model_id` 和 `endpoint`，如 `text_to_image`。
- `"dataset"` 每次运行读取 Hub 数据集中的一行，需指定 `dataset_id`、`dataset_config` 和 `dataset_split`。
- `"fn"` 表示 Python 函数，其 `fn` 值必须与 `bind=` 中的键一致。

`edges=` 只用于连接已绑定的 Python 函数。工作流文件一旦存在，就会忽略该参数。完整的 JSON 格式、部署方法和 ZeroGPU 配额见[工作流指南](https://www.gradio.app/guides/workflows)。

## 自定义 HTML 组件

如果需要大幅定制现有组件，或者 Gradio 没有所需的组件，可以使用 `gr.HTML`。其中 `html_template` 支持 `${}` JS 表达式和 `{{}}` Handlebars 语法，`css_template` 定义局部样式，`js_on_load` 负责交互逻辑。用 `props.value` 更新组件值，用 `trigger('event_name')` 触发 Gradio 事件。要复用组件，可继承 `gr.HTML` 并定义 `api_info()` 来支持 API 和 MCP。

详见[完整指南](https://www.gradio.app/guides/custom-HTML-components)和 `references/examples.md` 中的示例。

## 服务器模式

遇到以下需求时，选用 `gr.Server` 替代 `gr.Blocks`。

- 需要 Gradio 后端驱动完全自定义的前端，例如自己的 HTML、React 或 Svelte 界面。
- 需要在保留 Gradio API 端点的同时完全控制 FastAPI 服务器，包括自定义 GET/POST 路由、中间件和依赖注入。

详见[完整指南](https://www.gradio.app/guides/server-mode)和 `references/examples.md` 中的示例。

如果内置组件或可定制的 HTML 组件已能满足需求，优先使用这些组件。

## MCP 服务器

任何 Gradio 应用都可以通过 `demo.launch(mcp_server=True)` 作为 MCP 服务器运行，需要先执行 `pip install "gradio[mcp]"`。每个 API 端点都会成为一个 MCP 工具，通过 `/gradio_api/mcp/` 提供服务。工具说明和参数模式来自函数文档字符串与类型提示，请认真编写这两部分。

详见[完整指南](https://www.gradio.app/guides/building-mcp-server-with-gradio)。
