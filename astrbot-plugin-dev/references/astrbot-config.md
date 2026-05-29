# AstrBot 配置文件（data/cmd_config.json）

AstrBot 的配置文件位于 `data/cmd_config.json`。v4.0.0+ 支持多配置文件 —— `data/cmd_config.json` 作为默认配置 `default`，其他在 WebUI 创建的配置存储在 `data/config/` 目录（以 `abconf_` 开头）。

## 配置概览

```jsonc
{
    "config_version": 2,
    "platform_settings": { /* 见下文 */ },
    "provider": [],
    "provider_settings": { /* 见下文 */ },
    "provider_stt_settings": { /* 见下文 */ },
    "provider_tts_settings": { /* 见下文 */ },
    "provider_ltm_settings": { /* 见下文 */ },
    "content_safety": { /* 见下文 */ },
    "admins_id": ["astrbot"],
    "t2i": false,
    "t2i_word_threshold": 150,
    "t2i_strategy": "remote",
    "t2i_endpoint": "",
    "t2i_use_file_service": false,
    "t2i_active_template": "base",
    "http_proxy": "",
    "no_proxy": ["localhost", "127.0.0.1", "::1"],
    "dashboard": { "enable": true, "username": "astrbot", "password": "<md5>", "jwt_secret": "", "host": "0.0.0.0", "port": 6185 },
    "platform": [],
    "platform_specific": { /* 各平台独有设置 */ },
    "wake_prefix": ["/"],
    "log_level": "INFO",
    "trace_enable": false,
    "pip_install_arg": "",
    "pypi_index_url": "https://mirrors.aliyun.com/pypi/simple/",
    "timezone": "Asia/Shanghai",
    "callback_api_base": "",
    "default_kb_collection": "",
    "plugin_set": ["*"]
}
```

## 字段详解

### platform_settings

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `unique_session` | bool | `false` | 群组内按用户隔离会话 |
| `rate_limit` | object | `{time:60,count:30,strategy:"stall"}` | 限速；strategy: `stall` 或 `discard` |
| `reply_prefix` | string | `""` | 回复固定前缀 |
| `forward_threshold` | int | `1500` | QQ 平台：超过此字符数折叠为转发消息 |
| `enable_id_white_list` | bool | `true` | 启用 ID 白名单 |
| `id_whitelist` | list | `[]` | 允许的会话 ID（用 `/sid` 获取） |
| `id_whitelist_log` | bool | `true` | 记录白名单拦截日志 |
| `wl_ignore_admin_on_group` | bool | `true` | 管理员群消息绕过白名单 |
| `wl_ignore_admin_on_friend` | bool | `true` | 管理员私聊绕过白名单 |
| `reply_with_mention` | bool | `false` | 回复时 @ 用户 |
| `reply_with_quote` | bool | `false` | 回复时引用原消息 |
| `path_mapping` | list | `[]` | **v4.0.0 起已弃用** |
| `segmented_reply` | object | 见下方 | 分段回复设置 |
| `no_permission_reply` | bool | `true` | 无权限时回复提示 |
| `empty_mention_waiting` | bool | `true` | 纯 @ 消息后等待 60s 后续 |
| `empty_mention_waiting_need_reply` | bool | `true` | 等待触发时生成 LLM 回复 |
| `friend_message_needs_wake_prefix` | bool | `false` | 私聊需要唤醒前缀 |
| `ignore_bot_self_message` | bool | `false` | 忽略机器人自身消息 |
| `ignore_at_all` | bool | `false` | 忽略 @all 消息 |

**segmented_reply 子字段：**
- `enable` (bool, `false`) — 启用分段回复
- `only_llm_result` (bool, `true`) — 仅对 LLM 结果分段
- `interval_method` (`random`/`log`, `random`) — 间隔方法
- `interval` (`"1.5,3.5"`) — 随机间隔范围
- `log_base` (`2.6`) — 对数间隔基数
- `words_count_threshold` (`150`) — 分段字数阈值
- `regex` (`".*?[。？！~…]+|.+$"`) — 分段正则
- `content_cleanup_rule` (regex, `""`) — 内容清理规则

### provider_settings

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `enable` | bool | `true` | 启用 LLM 对话 |
| `default_provider_id` | string | `""` | 默认提供商 ID（空=列表第一个） |
| `default_image_caption_provider_id` | string | `""` | 图片描述提供商 ID |
| `image_caption_prompt` | string | `"请用中文描述图片"` | 图片描述提示词 |
| `provider_pool` | list | `["*"]` | 提供商池（待实现） |
| `wake_prefix` | string | `""` | 额外触发前缀（如 `chat` → `/chat`） |
| `web_search` | bool | `false` | 内置网页搜索 |
| `websearch_provider` | string | `"default"` | `default`(Google→Bing→Sogou) 或 `tavily` |
| `websearch_tavily_key` | list | `[]` | Tavily API 密钥 |
| `web_search_link` | bool | `false` | 回复中附带链接 |
| `display_reasoning_text` | bool | `false` | 显示模型推理过程 |
| `identifier` | bool | `false` | 提示词中添加群成员名 |
| `group_name_display` | bool | `false` | 向模型展示群名（仅 QQ） |
| `datetime_system_prompt` | bool | `true` | 系统提示词中包含时间 |
| `default_personality` | string | `"default"` | 默认人格 ID |
| `persona_pool` | list | `["*"]` | 人格池（待实现） |
| `prompt_prefix` | string | `"{{prompt}}"` | 用户提示模板 |
| `max_context_length` | int | `-1` | 最大对话轮数（-1=无限） |
| `dequeue_context_length` | int | `1` | 超限时丢弃的轮数 |
| `streaming_response` | bool | `false` | 流式输出（WebChat/Telegram/Lark） |
| `show_tool_use_status` | bool | `false` | 显示工具调用状态 |
| `streaming_segmented` | bool | `false` | 流式不支持时回退到分段回复 |
| `max_agent_step` | int | `30` | Agent 最大工具调用步数 |
| `tool_call_timeout` | int | `60` | 工具调用超时（秒，v4.3.5+） |

### provider_stt_settings / provider_tts_settings

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `stt.enable` | bool | `false` | 启用语音转文字 |
| `stt.provider_id` | string | `""` | STT 提供商 ID |
| `tts.enable` | bool | `false` | 启用文字转语音 |
| `tts.provider_id` | string | `""` | TTS 提供商 ID |
| `tts.dual_output` | bool | `false` | 同时发送文本和语音 |
| `tts.use_file_service` | bool | `false` | 以 HTTP 链接提供语音（需 callback_api_base） |

### provider_ltm_settings

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `group_icl_enable` | bool | `false` | 记录群聊用于上下文感知 |
| `group_message_max_cnt` | int | `300` | 最大记录条数 |
| `image_caption` | bool | `false` | 自动描述群聊图片 |
| `active_reply.enable` | bool | `false` | 启用主动回复 |
| `active_reply.method` | string | `"possibility_reply"` | 方法 |
| `active_reply.possibility_reply` | float | `0.1` | 回复概率 |
| `active_reply.whitelist` | list | `[]` | 允许的会话 ID |

### content_safety

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `also_use_in_response` | bool | `false` | 检查 LLM 回复安全性 |
| `internal_keywords.enable` | bool | `true` | 启用关键词检测 |
| `internal_keywords.extra_keywords` | list | `[]` | 额外关键词（支持正则） |
| `baidu_aip.enable` | bool | `false` | 启用百度 AI 审核（需 `pip install baidu-aip`） |
| `baidu_aip.app_id` | string | `""` | 百度 App ID |
| `baidu_aip.api_key` | string | `""` | 百度 API Key |
| `baidu_aip.secret_key` | string | `""` | 百度 Secret Key |

### dashboard / t2i / wake_prefix 等

| 字段 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `dashboard.enable` | bool | `true` | 启用 WebUI |
| `dashboard.username` | string | `"astrbot"` | WebUI 用户名 |
| `dashboard.password` | string | `<md5>` | MD5 密码（在 WebUI 修改） |
| `dashboard.jwt_secret` | string | `""` | JWT 密钥（自动生成） |
| `dashboard.host` | string | `"0.0.0.0"` | 监听地址 |
| `dashboard.port` | int | `6185` | 监听端口 |
| `t2i` | bool | `false` | 长消息启用文字转图 |
| `t2i_word_threshold` | int | `150` | 触发 T2I 的字符数阈值 |
| `t2i_strategy` | string | `"remote"` | `local` 或 `remote` |
| `t2i_endpoint` | string | `""` | 远程 T2I API URL（空=官方服务） |
| `t2i_use_file_service` | bool | `false` | 以 HTTP 链接提供图片 |
| `t2i_active_template` | string | `"base"` | 激活的 T2I 模板 |
| `wake_prefix` | list | `["/"]` | 唤醒前缀，不在白名单的会话无响应 |
| `log_level` | string | `"INFO"` | `DEBUG` / `INFO` / `WARNING` / `ERROR` / `CRITICAL` |
| `trace_enable` | bool | `false` | 记录执行追踪（可在管理面板查看） |
| `pip_install_arg` | string | `""` | 额外 pip 参数 |
| `pypi_index_url` | string | `"https://mirrors.aliyun.com/pypi/simple/"` | PyPI 镜像源 |
| `timezone` | string | `"Asia/Shanghai"` | IANA 时区 |
| `callback_api_base` | string | `""` | 回调基础 URL（文件服务、插件回调） |
| `default_kb_collection` | string | `""` | 默认知识库（RAG） |
| `plugin_set` | list | `["*"]` | 启用的插件（`*`=全部） |

### admins_id

管理员 ID 列表。可通过 `/op` 和 `/deop` 命令管理。默认：`["astrbot"]`。
