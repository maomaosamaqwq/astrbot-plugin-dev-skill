# 国际化、KV 存储、文转图、会话控制

## 国际化（i18n）

目录结构：
```
your_plugin/
└── .astrbot-plugin/
    └── i18n/
        ├── zh-CN.json
        └── en-US.json
```

内容格式：
```json
{
    "metadata": {
        "display_name": "天气查询器",
        "short_desc": "一句话天气查询",
        "desc": "查询天气并提供出行建议。"
    },
    "config": {
        "enable": {
            "description": "是否启用",
            "hint": "是否启动天气查询功能"
        },
        "mode": {
            "description": "模式",
            "labels": ["快速", "安全"]
        }
    },
    "pages": {
        "settings": {
            "title": "设置",
            "description": "修改插件配置。",
            "save": "保存",
            "reset": "重置"
        }
    }
}
```

**兜底规则**：前端显示缺失字段时，会回退到 metadata.yaml / _conf_schema.json 中的默认文案。

## SharedPreferences (sp)

`from astrbot.api import sp` — 基于数据库的轻量偏好设置，持久化存储小数据。

### 会话级别（按 `unified_msg_origin` 隔离）

```python
from astrbot.api import sp

# 读取
value = await sp.session_get(umo, "my_key", default=None)

# 写入
await sp.session_put(umo, "my_key", {"data": 123})

# 删除
await sp.session_remove(umo, "my_key")
```

### 全局级别

```python
# 读取
value = await sp.global_get("my_key", default=0)

# 写入
await sp.global_put("my_key", 42)

# 删除
await sp.global_remove("my_key")
```

### 批量操作

```python
# 批量获取（scope 可选 "umo" 或 "global"）
all_prefs = await sp.range_get_async("umo", umo)
# all_prefs: list[Preference]，每条的 value["val"] 为实际值

# 清空某范围的所有数据
await sp.clear_async("umo", umo)
```

### 已弃用的同步方法（避免使用）

```python
sp.get(key, scope=..., scope_id=...)
sp.put(key, value, scope=..., scope_id=...)
sp.remove(key, scope=..., scope_id=...)
sp.clear(scope=..., scope_id=...)
```

> **提示**：sp API 适用于配置项、计数器、用户状态标记等轻量数据。大量数据建议用插件自有的数据库。

## KV 存储

### KV 存储（v4.9.2+）
```python
await self.put_kv_data("key", value)
value = await self.get_kv_data("key", default=None)
await self.delete_kv_data("key")
```

### 文件存储
```python
from pathlib import Path
from astrbot.core.utils.astrbot_path import get_astrbot_data_path

plugin_data_path = Path(get_astrbot_data_path()) / "plugin_data" / self.name
```

### StarTools.get_data_dir()

使用 `StarTools.get_data_dir()` 自动获取插件专属数据目录：

```python
from astrbot.api.star import StarTools

data_dir = StarTools.get_data_dir()
# 返回 pathlib.Path，自动创建目录
# 实际路径: data/plugin_data/<plugin_name>/
```

> **提示**：推荐使用 `StarTools.get_data_dir()` 而非手动拼接路径，会自动读取插件元数据名称。

## 文转图

### 简单使用
```python
@filter.command("image")
async def on_image(self, event: AstrMessageEvent, text: str):
    url = await self.text_to_image(text)  # 返回 URL
    # path = await self.text_to_image(text, return_url=False)  # 保存到本地
    yield event.image_result(url)
```

### 自定义 HTML 模板（Jinja2）
```python
TMPL = '''
<div style="font-size: 32px;">
<h1 style="color: black">Todo List</h1>
<ul>
{% for item in items %}
    <li>{{ item }}</li>
{% endfor %}
</div>
'''

@filter.command("todo")
async def custom_t2i(self, event: AstrMessageEvent):
    url = await self.html_render(TMPL, {"items": ["吃饭", "睡觉", "打豆豆"]})
    yield event.image_result(url)
```

**渲染选项：** 参考 Playwright screenshot API，支持 timeout, type, quality, full_page, clip, scale 等。

## 会话等待

当需要等待用户进一步输入时：

```python
from astrbot.core.utils.session_waiter import session_waiter, SessionController, SessionFilter

@filter.command("成语接龙")
async def handle_idiom(self, event: AstrMessageEvent):
    try:
        yield event.plain_result("请发一个成语~")

        @session_waiter(timeout=60, record_history_chains=False)
        async def waiter(controller: SessionController, event: AstrMessageEvent):
            text = event.message_str
            if text == "退出":
                await event.send(event.plain_result("已退出~"))
                controller.stop()
                return
            # ...处理游戏逻辑...
            controller.keep(timeout=60, reset_timeout=True)

        await waiter(event)
    except TimeoutError:
        yield event.plain_result("超时了！")
    except Exception as e:
        yield event.plain_result(f"错误: {e}")
    finally:
        event.stop_event()
```

### 自定义会话 ID
```python
class CustomFilter(SessionFilter):
    def filter(self, event: AstrMessageEvent) -> str:
        return event.get_group_id() if event.get_group_id() else event.unified_msg_origin

await waiter(event, session_filter=CustomFilter())
```

## 对话管理

用于管理 LLM 对话历史：

```python
conv_mgr = self.context.conversation_manager
uid = event.unified_msg_origin

# 获取当前会话 ID
curr_cid = await conv_mgr.get_curr_conversation_id(uid)

# 获取会话对象
from astrbot.core.conversation_mgr import Conversation
conversation = await conv_mgr.get_conversation(uid, curr_cid)
# conversation: { platform_id, user_id, cid, history, title, persona_id, created_at, updated_at }

# 新建会话
new_cid = await conv_mgr.new_conversation(uid)

# 切换会话
await conv_mgr.switch_conversation(uid, new_cid)

# 添加消息对
from astrbot.core.agent.message import AssistantMessageSegment, UserMessageSegment, TextPart
user_msg = UserMessageSegment(content=[TextPart(text="hi")])
llm_resp = await self.context.llm_generate(chat_provider_id=provider_id, contexts=[user_msg])
await conv_mgr.add_message_pair(
    cid=curr_cid,
    user_message=user_msg,
    assistant_message=AssistantMessageSegment(content=[TextPart(text=llm_resp.completion_text)]),
)

# 删除会话
await conv_mgr.delete_conversation(uid, conversation_id=None)  # None=删除当前

# 获取所有会话
conversations = await conv_mgr.get_conversations(uid)

# 更新会话
await conv_mgr.update_conversation(uid, conversation_id, history="...", title="...", persona_id="...")
```

**Conversation 类型定义：**
```python
from dataclasses import dataclass

@dataclass
class Conversation:
    platform_id: str
    user_id: str
    cid: str            # UUID
    history: str = ""
    title: str | None = ""
    persona_id: str | None = ""
    created_at: int = 0
    updated_at: int = 0
```

## 人格管理

用于管理 LLM 人格设定：

```python
persona_mgr = self.context.persona_manager

# 获取人格
persona = await persona_mgr.get_persona("persona_id")

# 获取所有人格
personas = await persona_mgr.get_all_personas()

# 创建人格
persona = await persona_mgr.create_persona(
    persona_id="my_persona",
    system_prompt="你是一只猫",
    begin_dialogs=["你好", "你好，有什么可以帮你的吗？"],
    tools=None,           # None=全部启用, []=禁用全部
)

# 更新人格
await persona_mgr.update_persona(
    persona_id="my_persona",
    system_prompt="新的提示词",
)

# 删除人格
await persona_mgr.delete_persona("my_persona")

# 获取默认人格 v3 格式
from astrbot.core.astr_agent_context import Personality
personality: Personality = await persona_mgr.get_default_persona_v3(umo)
```

**Persona 类型定义（v4.0.0+）：**
```python
class Persona(SQLModel, table=True):
    persona_id: str
    system_prompt: str
    begin_dialogs: Optional[list] = None      # 开场对话
    tools: Optional[list] = None               # None=全部, []=关闭
    created_at: datetime
    updated_at: datetime
```

## 事件控制

### 停止事件

```python
@filter.command("check_ok")
async def check_ok(self, event: AstrMessageEvent):
    ok = self.check()
    if not ok:
        yield event.plain_result("检查未通过")
        event.stop_event()  # 停止事件传播
```

事件停止后，后续步骤（包括其他 handler、LLM 请求）都不会再执行。

### 继续事件

```python
event.continue_event()  # 恢复被停止的事件
event.is_stopped()      # 检查事件是否已停止
```

### 阻止默认 LLM

```python
event.should_call_llm(False)  # 阻止 AstrBot 默认的 LLM 响应
```

### 钩子限制

事件钩子（如 `on_llm_request`、`on_decorating_result` 等）**不能**与 `@filter.command`、`@filter.command_group`、`@filter.event_message_type`、`@filter.platform_adapter_type` 或 `@filter.permission_type` 同时使用。

### 钩子内发送消息

事件钩子内**不能使用 `yield` 发送消息**，应使用 `event.send()` 直接发送：

```python
@filter.on_waiting_llm_request()
async def on_waiting(self, event: AstrMessageEvent):
    await event.send("🤔 正在思考...")  # 正确：使用 send()
    # yield event.plain_result("...")  # ❌ 错误，钩子不能用 yield 发送
```

## 知识库（RAG）

AstrBot 内置知识库系统，支持文档上传、分块、检索和完整的 RAG 流程。

### 知识库管理器

```python
kb_mgr = self.context.kb_manager
```

### 核心 API（KnowledgeBaseManager）

| 方法 | 说明 |
|------|------|
| `list_kbs()` | 列出所有知识库，返回 `list[KnowledgeBase]` |
| `get_kb(kb_id)` | 通过 ID 获取知识库，返回 `KBHelper` |
| `get_kb_by_name(kb_name)` | 通过名称获取知识库，返回 |
| `create_kb(kb_name, ...)` | 创建知识库（需提供 `embedding_provider_id`） |
| `update_kb(kb_id, ...)` | 更新知识库信息 |
| `delete_kb(kb_id)` | 删除知识库 |
| `retrieve(query, kb_names, top_k_fusion, top_m_final)` | 检索知识库，返回 `{context_text, results}` |

### KnowledgeBase 模型

```python
class KnowledgeBase:
    kb_id: str           # UUID
    kb_name: str         # 知识库名称
    description: str     # 描述
    emoji: str           # 表情（默认 📚）
    embedding_provider_id: str  # Embedding 提供者 ID（必需）
    rerank_provider_id: str     # Rerank 提供者 ID（可选）
    chunk_size: int      # 分块大小（默认 512）
    chunk_overlap: int   # 分块重叠（默认 50）
    top_k_dense: int     # 密集检索 TopK（默认 50）
    top_k_sparse: int    # 稀疏检索 TopK（默认 50）
    top_m_final: int     # 最终返回条数（默认 5）
    doc_count: int       # 文档数量
    chunk_count: int     # 分块数量
```

### KBHelper 操作

```python
# 上传文档
doc = await kb_helper.upload_document(
    file_name="guide.pdf",
    file_content=bytes_data,
    file_type="pdf",
    chunk_size=512,
    chunk_overlap=50,
    batch_size=32,
    progress_callback=my_progress_callback,  # (stage, current, total)
)

# 预分块文本上传（直接传入文本列表）
doc = await kb_helper.upload_document(
    file_name="custom_notes.txt",
    file_content=None,
    file_type="txt",
    pre_chunked_text=["第1段...", "第2段..."],
)
```

### 从插件中检索知识库

```python
from astrbot.core.tools.knowledge_base_tools import retrieve_knowledge_base

context_text = await retrieve_knowledge_base(
    query="用户搜索的关键词",
    umo=event.unified_msg_origin,
    context=self.context,
)
# context_text 为检索到的文本，None 表示无结果
```

### 内置知识库 Tool（LLM 自动调用）

AstrBot 内置了 `KnowledgeBaseQueryTool`（`astr_kb_search`），在 Agent 模式下可自动根据用户意图检索知识库。你也可以直接注册类似 Tool。

### 支持的文件格式

- 文本（`.txt`）
- PDF（`.pdf`）
- EPUB（`.epub`）
- URL 抓取（`extract_text_from_url`）
- 图片中的文字（自动 OCR 提取）

### KnowledgeBaseQueryTool（内置）

```python
@builtin_tool(config={...})
@dataclass
class KnowledgeBaseQueryTool(FunctionTool[AstrAgentContext]):
    name: str = "astr_kb_search"
    description: str = "Query the knowledge base for facts or relevant context."
    # 自动根据 session 和用户全局配置读取关联知识库
    async def call(self, context, **kwargs):
        result = await retrieve_knowledge_base(
            query=kwargs["query"],
            umo=context.context.event.unified_msg_origin,
            context=context.context.context,
        )
        return result or "No relevant knowledge found."
```

### 配置说明

知识库相关配置位于 `cmd_config.json` 中的 `provider_settings` 下：
- `default_kb_collection` — 默认知识库名称
- `kb_names` — 全局关联的知识库名称列表
- `kb_final_top_k` — 最终返回的条数

### 会话级知识库覆盖

可为特定会话指定不同的知识库配置：

```python
from astrbot.api import sp

# 设置会话知识库
await sp.session_set(umo, "kb_config", {
    "kb_ids": ["kb_id_1", "kb_id_2"],
    "top_k": 10,
})
```

## 杂项

### 获取信息平台实例
```python
@filter.command("test")
async def test_(self, event: AstrMessageEvent):
    platform_id = event.get_platform_id()
    platform = self.context.get_platform_inst(platform_id)
```

### 调用 QQ 协义 API
```python
@filter.command("helloworld")
async def helloworld(self, event: AstrMessageEvent):
    if event.get_platform_name() == "aiocqhttp":
        from astrbot.core.platform.sources.aiocqhttp.aiocqhttp_message_event import AiocqhttpMessageEvent
        assert isinstance(event, AiocqhttpMessageEvent)
        client = event.bot
        payload = {"message_id": event.message_obj.message_id}
        ret = await client.api.call_action('delete_msg', **payload)
```

### 获取当前所有插件
```python
plugins = self.context.get_all_stars()
```

### 获取某插件元数据
```python
metadata = self.context.get_registered_star("plugin_name")
```

### 获取所有平台实例
```python
from astrbot.api.platform import Platform
platforms = self.context.platform_manager.get_insts()
```

## StarTools 工具类

`from astrbot.api.star import StarTools` — 提供便捷工具函数：

```python
from astrbot.api.star import StarTools
from astrbot.api.platform import MessageMember
import astrbot.api.message_components as Comp

# 手动构造 AstrBotMessage
message_obj = await StarTools.create_message(
    type="GroupMessage",
    self_id="robot_id",
    session_id="user_id",
    sender=MessageMember(user_id="123456", nickname="昵称"),
    message=[Comp.Plain("你好")],
    message_str="你好",
    group_id="group_id",
)

# 提交自定义事件到平台（目前仅 aiocqhttp）
await StarTools.create_event(
    abm=message_obj,
    platform="aiocqhttp",
    is_wake=True,  # True = 会触发 LLM 响应
)

# 根据 QQ 号/群号直接发消息（目前仅 aiocqhttp）
await StarTools.send_message_by_id(
    type="PrivateMessage",  # 或 "GroupMessage"
    id="qq_number_or_group_id",
    message_chain=MessageChain().message("你好"),
    platform="aiocqhttp",
)

# 注册/启用/停用 LLM 工具
StarTools.activate_llm_tool("tool_name")
StarTools.deactivate_llm_tool("tool_name")
StarTools.register_llm_tool(name, func_args, desc, func_obj)

# 获取插件数据目录
data_dir = StarTools.get_data_dir()  # 自动创建 data/plugin_data/<plugin_name>/
```

## Context 完整方法

`context` 是 `Context` 类的实例（来自 `from astrbot.api.star import Context`），提供全面的 API：

### Provider 相关

```python
# 获取所有 Provider
all_providers = context.get_all_providers()               # LLM Provider
all_tts = context.get_all_tts_providers()                 # TTS Provider
all_stt = context.get_all_stt_providers()                 # STT Provider
all_emb = context.get_all_embedding_providers()           # Embedding Provider

# 获取当前使用中的 Provider
using_provider = context.get_using_provider(umo)          # 当前 LLM Provider
using_tts = context.get_using_tts_provider(umo)           # 当前 TTS Provider
using_stt = context.get_using_stt_provider(umo)           # 当前 STT Provider

# 通过 ID 获取任意类型 Provider
provider = context.get_provider_by_id("provider_id")

# 获取当前会话的 Provider ID
provider_id = await context.get_current_chat_provider_id(umo)

# 注册 Provider
context.register_provider(my_provider)
```

### LLM Tool 管理

```python
# 激活/停用 Tool
context.activate_llm_tool("tool_name")
context.deactivate_llm_tool("tool_name")

# 获取 Tool 管理器
tool_mgr = context.get_llm_tool_manager()

# 添加 LLM 工具
context.add_llm_tools(Tool1(), Tool2())
```

### 配置与数据库

```python
# 获取配置（umo 可选，提供 umo 可获取特定会话配置）
config = context.get_config(umo=None)

# 获取数据库实例
db = context.get_db()
```

### Web API

```python
# 注册 Web API（Pages 中使用）
context.register_web_api(
    route="/my_plugin/ping",
    view_handler=self.handle_ping,
    methods=["GET"],
    desc="Ping endpoint",
)
```

### 插件管理

```python
# 获取所有已注册插件
all_stars = context.get_all_stars()

# 按名称获取某插件的元数据
metadata = context.get_registered_star("plugin_name")
```
