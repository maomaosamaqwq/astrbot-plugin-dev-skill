# AstrBot 插件开发技能 🐾

OpenClaw 上的 AstrBot 插件开发指南 Skill。

## 这是什么？

这个 Skill 为 OpenClaw AI 助手提供了完整的 **AstrBot 插件开发知识**，当用户询问 AstrBot 插件开发相关问题时，OpenClaw 会自动加载本 Skill 来提供准确、详细的回答。

## 涵盖内容

### 基础入门
- 最小插件实例（`Star` 类、`@register` 装饰器）
- 项目结构规范
- `metadata.yaml` 配置详解
- 开发原则与最佳实践

### 消息处理
- 指令注册 (`@filter.command`)
- 指令组与嵌套组 (`@filter.command_group`)
- 指令别名 (`alias`)
- 事件类型过滤（私聊/群聊/平台/权限）
- 事件钩子（`on_llm_request`、`on_decorating_result`、`on_agent_begin/done` 等）
- 事件传播控制 (`event.stop_event()`)

### 消息发送
- 被动回复（`yield event.plain_result()`）
- 主动消息（`self.context.send_message()`）
- 富媒体消息（`MessageChain` + `Comp.Image`/`Comp.Record`/`Comp.Video`/`Comp.At` 等）

### 插件配置
- `_conf_schema.json` 完整字段说明（string/int/bool/object/dict/file/template_list 等类型）
- `_special` 字段（`select_provider`、`select_persona`、`select_knowledgebase`）
- 代码中使用 `AstrBotConfig`

### AI 与 LLM 集成
- 获取当前会话模型 ID
- 调用大模型 (`context.llm_generate()`)
- 定义 Tool 的两种方式（`@filter.llm_tool` / `@dataclass` + `add_llm_tools()`）
- 调用 Agent (`context.tool_loop_agent()`)
- Multi-Agent（agent-as-tool 模式）
- 对话管理器
- 人格管理器

### 进阶功能
- 插件 Pages（Dashboard bridge API）
- 国际化（i18n）
- KV 存储与文件存储
- 文字转图片（HTML + Jinja2 模板渲染）
- 会话控制（`session_waiter`、`SessionController`、`SessionFilter`）
- 调用平台特定 API（如 QQ 协议端）

### 新增补充
- **AstrBot HTTP API**（v4.18.0+ REST API，API Key 认证）
- **平台适配器开发**（`@register_platform_adapter`、`convert_message`、平台事件实现）
- **配置文件详解**（`data/cmd_config.json` 全部字段说明，含安全设置、分段回复等）
- **事件控制**（`stop_event()`、钩子限制、钩子内发消息规范）

## 文件结构

```
astrbot-plugin-dev/
├── SKILL.md                        # 主指南
└── references/
    ├── project-structure.md        # 项目结构与 metadata.yaml
    ├── message-events.md           # 消息事件与指令
    ├── send-message.md             # 消息发送
    ├── config.md                   # 插件配置
    ├── pages.md                    # 插件 Pages
    ├── ai-and-tools.md             # AI 与 LLM 工具
    ├── other-features.md           # 国际化、存储、文转图、会话控制、事件控制、对话管理器、人格管理器
    ├── astrbot-config.md           # AstrBot 配置文件详解（新增）
    ├── http-api.md                 # HTTP API 参考（新增）
    └── platform-adapter.md         # 平台适配器开发（新增）
```

## 数据来源

内容整理自 [AstrBot 官方开发文档](https://docs.astrbot.app/dev/star/guides/)，并参考了社区插件 [CodeMage](https://github.com/qa296/astrbot_plugin_codemage) 中聚合的开发者文档。

## 使用方式

本 Skill 适用于 OpenClaw 平台。安装后，当用户询问 AstrBot 插件相关问题时，OpenClaw 会自动加载本 Skill 来提供帮助。

## 许可证

MIT
