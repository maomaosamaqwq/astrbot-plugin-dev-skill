---
name: astrbot-plugin-dev
description: AstrBot 插件开发指南。使用于需要开发 AstrBot 插件、了解 AstrBot 插件 API、排查插件兼容性问题、修改插件代码以适应新版 AstrBot API 的场景。涵盖项目结构、metadata.yaml、@register 装饰器、指令/事件监听、消息发送、配置、Pages、i18n、AI/Tool/Agent 调用、KV 存储、文转图、会话控制等。
---

# AstrBot 插件开发指南

## 快速开始

### 最小实例

```python
from astrbot.api.event import filter, AstrMessageEvent
from astrbot.api.star import Context, Star, register

@register(name="my_plugin", desc="我的描述", author="your_name", version="0.1.0")
class MyPlugin(Star):
    def __init__(self, context: Context):
        super().__init__(context)

    @filter.command("helloworld")
    async def helloworld(self, event: AstrMessageEvent):
        '''一个简单的 hello world 指令'''
        yield event.plain_result(f"Hello, {event.get_sender_name()}!")

    async def terminate(self):
        '''插件卸载/停止时调用'''
        pass
```

**关键点：**
- 插件需继承 `Star`，入口文件必须是 `main.py`
- `@register(name, desc, author, version)` 在 **v4.25.1 后必须传全 4 个参数**
- `__init__` 接收 `context: Context` 和可选的 `config: AstrBotConfig`
- Handler 方法写在类下面，前两个参数为 `self` 和 `event`

## 项目结构

详见 `references/project-structure.md`

### metadata.yaml 关键字段
```yaml
name: astrbot_plugin_<name>
author: <author>
version: 0.1.0
description: 插件描述
astrbot_version: ">=4.16,<5"  # 可选，约束版本
support_platforms: [telegram, discord]  # 可选
```

## 信息事件与指令

详见 `references/message-events.md`

### 匹配模式
- **指令：** `@filter.command("name")` / `@filter.command_group("name")`
- **事件类型过滤：** `@filter.event_message_type(EventMessageType.ALL)`
- **正则匹配：** `@filter.regex("pattern")` — 不受 `wake_prefix` 制约
- **自定义过滤器：** `@filter.custom_filter(MyCustomFilter)` — AND/OR 逻辑组合
- **监听钩子：** `@filter.on_llm_request()`, `@filter.on_agent_begin()` 等

### 新事件钩子（v4.x 新增）

| 装饰器 | 说明 |
|------|------|
| `@filter.on_waiting_llm_request()` | LLM 调用前排队等待时触发，适合发"正在思考..." |
| `@filter.on_plugin_error()` | 插件处理消息异常时触发，可屏蔽默认报错 |
| `@filter.on_plugin_loaded()` | 插件加载完成时触发 |
| `@filter.on_plugin_unloaded()` | 插件卸载完成时触发 |
| `@filter.on_platform_loaded()` | 平台适配器加载完成时触发 |

## 消息发送

详见 `references/send-message.md`

## 插件配置

详见 `references/config.md`

## 使用 Pages

详见 `references/pages.md`

## AI 与 LLM 调用

详见 `references/ai-and-tools.md`

### Tool 注册对比
| 方式 | 适用场景 | 示例 |
|------|----------|------|
| `@filter.llm_tool()` | 简单工具，自动注册 LLM | 天气查询、数据处理 |
| `@dataclass` + `add_llm_tools()` | 复杂工具，需手动定义 schema | Multi-Agent、动态注册工具 |
| `@agent(name, instruction, tools)` | 注册 Agent（实际上是 HandoffTool），已标记 Deprecated | 推荐直接用 `tool_loop_agent` + 自定义 Multi-Agent |

## 国际化、KV 存储、文转图、会话控制

详见 `references/other-features.md`

### SharedPreferences (sp) & StarTools

详见 `references/other-features.md` 中的以下章节：
- **SharedPreferences (sp)** — `from astrbot.api import sp` 的偏好设置 API
- **StarTools 工具类** — `from astrbot.api.star import StarTools` 的便捷工具
- **KV 存储** — `put_kv_data` / `get_kv_data` / `delete_kv_data`

## 插件发布

1. 将插件上传到 GitHub 仓库
2. 前往 [AstrBot 插件市场](https://plugins.astrbot.app) 注册登录 + 发布按钮
3. 填写信息并提交 Issue 到 AstrBot 仓库
4. 大小限制：zip 压缩后小于 16MB
5. 携带图片等资源时注意压缩，并在 `.gitignore` 排除非必要文件

## AstrBot HTTP API

详见 `references/http-api.md`

v4.18.0+ 提供基于 API Key 的 REST API，支持查询、会话管理、文件上传和发送消息等。

## 编写平台适配器

详见 `references/platform-adapter.md`

AstrBot 支持以插件形式编写平台适配器，使用 `@register_platform_adapter` 装饰器注册自定义平台。

## AstrBot 配置文件说明

详见 `references/astrbot-config.md`

`data/cmd_config.json` 包含字段说明，包括 platform_settings、provider_settings、全局设置等。

## 版本与兼容性注意

### v4.x API 变化
- `@register` 从 3 个参数变为 4 个参数，v4.25.1 强制 `author` 和 `version`
- `context.register_llm_tool()` 已废弃，改用 `context.add_llm_tools()`
- LLM 调用推荐使用 `context.llm_generate()` + `context.tool_loop_agent()`（v4.5.7+）
- KV 存储使用 `put_kv_data` / `get_kv_data` / `delete_kv_data`（v4.9.2+）
- `context.register_provider()` 可用于注册自定义 Provider

### 开发原则
- 持久化数据存到 `data/` 目录，不要放在插件目录
- 使用 `aiohttp`、`httpx` 等异步库，不要用 `requests`
- 用 `ruff` 格式化代码
- Handler 建议写注释，AstrBot 会自动生成 API 文档
- 不要在 `system_prompt` 中放每轮变化的内容 — 改用 `extra_user_content_parts`
