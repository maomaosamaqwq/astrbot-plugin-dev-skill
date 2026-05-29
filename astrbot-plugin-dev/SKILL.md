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

@register(name="my_plugin", desc="插件描述", author="your_name", version="0.1.0")
class MyPlugin(Star):
    def __init__(self, context: Context):
        super().__init__(context)

    @filter.command("helloworld")
    async def helloworld(self, event: AstrMessageEvent):
        '''这是一个 hello world 指令'''
        yield event.plain_result(f"Hello, {event.get_sender_name()}!")

    async def terminate(self):
        '''插件被卸载/停用时调用'''
        pass
```

**关键点：**
- 插件类继承 `Star`，必须放在 `main.py`
- `@register(name, desc, author, version)` — **v4.25.1 必须传全部 4 个参数**
- `__init__` 接收 `context: Context` 和可选的 `config: AstrBotConfig`
- Handler 必须写在插件类中，前两个参数为 `self` 和 `event`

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

## 消息事件与指令

详见 `references/message-events.md`

### 常见模式
- **指令：** `@filter.command("name")` / `@filter.command_group("name")`
- **监听所有：** `@filter.event_message_type(EventMessageType.ALL)`
- **钩子：** `@filter.on_llm_request()`, `@filter.on_agent_begin()` 等

## 消息发送

详见 `references/send-message.md`

## 插件配置

详见 `references/config.md`

## 插件 Pages

详见 `references/pages.md`

## AI 与 LLM 工具

详见 `references/ai-and-tools.md`

### Tool 注册对比
| 方式 | 适用场景 | 示例 |
|------|----------|------|
| `@filter.llm_tool()` | 简单工具，自动注入 LLM | 天气查询、简单数据处理 |
| `@dataclass` + `add_llm_tools()` | 复杂工具，需手动控制 schema | Multi-Agent、动态工具注册 |

## 国际化、存储、文转图、会话控制

详见 `references/other-features.md`

## 插件发布

1. 将代码推送到 GitHub 仓库
2. 前往 [AstrBot 插件市场](https://plugins.astrbot.app) 点击右下角 + 按钮
3. 填写信息后提交 Issue 到 AstrBot 仓库
4. 大小限制：zip 包不超过 16MB
5. 包含图片等资源时注意压缩，添加 `.gitignore` 排除非必需文件

## AstrBot HTTP API

详见 `references/http-api.md`

v4.18.0+ 提供基于 API Key 的 REST API，支持聊天、会话管理、文件上传、主动消息等。

## 开发平台适配器

详见 `references/platform-adapter.md`

AstrBot 支持以插件形式接入新平台，使用 `@register_platform_adapter` 装饰器注册适配器。

## AstrBot 配置文件详解

详见 `references/astrbot-config.md`

`data/cmd_config.json` 的完整字段说明，包含 platform_settings、provider_settings、安全设置等。

## 兼容性注意事项

### v4.x API 变更
- `@register` 从 3 参数变为 4 参数（v4.25.1 强制 `author` 和 `version`）
- `context.register_llm_tool()` 已弃用，改用 `context.add_llm_tools()`
- LLM 调用推荐使用 `context.llm_generate()` + `context.tool_loop_agent()`（v4.5.7+）
- KV 存储使用 `put_kv_data` / `get_kv_data` / `delete_kv_data`（v4.9.2+）

### 开发原则
- 持久化数据存于 `data/` 目录，不存插件自身目录
- 使用 `aiohttp`、`httpx` 等异步库，不要用 `requests`
- 用 `ruff` 格式化代码
- Handler 添加注释，AstrBot 会解析用于生成文档
- 不要在 `system_prompt` 中放每轮变化的内容 → 用 `extra_user_content_parts`
