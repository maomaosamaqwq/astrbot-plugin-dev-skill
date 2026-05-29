# 国际化、存储、文转图、会话控制与杂项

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
        "display_name": "天气助手",
        "short_desc": "一句话天气查询。",
        "desc": "查询天气并提供出行建议。"
    },
    "config": {
        "enable": {
            "description": "启用",
            "hint": "是否启用这个插件。"
        },
        "mode": {
            "description": "模式",
            "labels": ["快速", "安全"]
        }
    },
    "pages": {
        "settings": {
            "title": "设置",
            "description": "管理高级设置。",
            "save": "保存",
            "reset": "重置"
        }
    }
}
```

**回退规则：** 当前语言缺失字段时回退到 metadata.yaml / _conf_schema.json 中的默认文案。

## 插件存储

### KV 存储（v4.9.2+）
```python
await self.put_kv_data("key", value)
value = await self.get_kv_data("key", default=None)
await self.delete_kv_data("key")
```

### 大文件存储
```python
from pathlib import Path
from astrbot.core.utils.astrbot_path import get_astrbot_data_path

plugin_data_path = Path(get_astrbot_data_path()) / "plugin_data" / self.name
```

## 文转图

### 基本使用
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
    url = await self.html_render(TMPL, {"items": ["吃饭", "睡觉", "玩原神"]})
    yield event.image_result(url)
```

**渲染选项：** 参考 Playwright screenshot API（timeout, type, quality, full_page, clip, scale 等）。

## 会话控制

适用于需要多次交互的场景（如成语接龙）：

```python
from astrbot.core.utils.session_waiter import session_waiter, SessionController, SessionFilter

@filter.command("成语接龙")
async def handle_idiom(self, event: AstrMessageEvent):
    try:
        yield event.plain_result("请发送一个成语~")

        @session_waiter(timeout=60, record_history_chains=False)
        async def waiter(controller: SessionController, event: AstrMessageEvent):
            text = event.message_str
            if text == "退出":
                await event.send(event.plain_result("已退出~"))
                controller.stop()
                return
            # ...处理成语逻辑...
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

## 对话管理器

用于管理 LLM 会话历史。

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

## 人格管理器

用于管理 LLM 人格设置。

```python
persona_mgr = self.context.persona_manager

# 获取人格
persona = await persona_mgr.get_persona("persona_id")

# 获取所有人格
personas = await persona_mgr.get_all_personas()

# 创建人格
persona = await persona_mgr.create_persona(
    persona_id="my_persona",
    system_prompt="你是一个助手",
    begin_dialogs=["你好", "你好！有什么可以帮助你的吗？"],
    tools=None,           # None=全部工具, []=禁用全部
)

# 更新人格
await persona_mgr.update_persona(
    persona_id="my_persona",
    system_prompt="新的提示词",
)

# 删除人格
await persona_mgr.delete_persona("my_persona")

# 获取默认人格（v3 格式）
from astrbot.core.astr_agent_context import Personality
personality: Personality = await persona_mgr.get_default_persona_v3(umo)
```

**Persona 类型定义（v4.0.0+）：**
```python
class Persona(SQLModel, table=True):
    persona_id: str
    system_prompt: str
    begin_dialogs: Optional[list] = None      # 开场对话
    tools: Optional[list] = None               # None=全部, []=无
    created_at: datetime
    updated_at: datetime
```

## 事件控制

### 停止事件传播

```python
@filter.command("check_ok")
async def check_ok(self, event: AstrMessageEvent):
    ok = self.check()
    if not ok:
        yield event.plain_result("检查未通过")
        event.stop_event()  # 停止事件传播
```

当事件传播被停止后，后续步骤（如其他插件的 handler、LLM 请求）都不会执行。

### 监听器限制

事件钩子（如 `on_llm_request`、`on_decorating_result` 等）**不能**与 `@filter.command`、`@filter.command_group`、`@filter.event_message_type`、`@filter.platform_adapter_type` 或 `@filter.permission_type` 同时使用。

### 钩子内发送消息

事件钩子内部**不能使用 `yield` 发送消息**，应使用 `event.send()` 直接发送。

## 知识库（RAG）

AstrBot 内置知识库系统，支持文档上传、分块、向量化、检索的完整 RAG 流程。

### 知识库管理器

```python
kb_mgr = self.context.kb_manager
```

### 核心 API（KnowledgeBaseManager）

| 方法 | 说明 |
|------|------|
| `list_kbs()` | 列出所有知识库，返回 `list[KnowledgeBase]` |
| `get_kb(kb_id)` | 通过 ID 获取知识库助手 `KBHelper` |
| `get_kb_by_name(kb_name)` | 通过名称获取知识库助手 |
| `create_kb(kb_name, ...)` | 创建知识库（必须提供 `embedding_provider_id`） |
| `update_kb(kb_id, ...)` | 更新知识库配置 |
| `delete_kb(kb_id)` | 删除知识库 |
| `retrieve(query, kb_names, top_k_fusion, top_m_final)` | 检索知识库，返回 `{context_text, results}` |

### KnowledgeBase 模型

```python
class KnowledgeBase:
    kb_id: str           # UUID
    kb_name: str         # 知识库名称
    description: str     # 描述
    emoji: str           # 表情（默认 📚）
    embedding_provider_id: str  # Embedding 提供商 ID（必需）
    rerank_provider_id: str     # Rerank 提供商 ID（可选）
    chunk_size: int      # 分块大小（默认 512）
    chunk_overlap: int   # 分块重叠（默认 50）
    top_k_dense: int     # 稠密检索 TopK（默认 50）
    top_k_sparse: int    # 稀疏检索 TopK（默认 50）
    top_m_final: int     # 最终返回条数（默认 5）
    doc_count: int       # 文档数量
    chunk_count: int     # 分块数量
```

### KBHelper 方法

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

# 预分块文本上传（直接传纯文本块列表）
doc = await kb_helper.upload_document(
    file_name="custom_notes.txt",
    file_content=None,
    file_type="txt",
    pre_chunked_text=["块1内容...", "块2内容..."],
)
```

### 从插件中检索知识库

```python
from astrbot.core.tools.knowledge_base_tools import retrieve_knowledge_base

context_text = await retrieve_knowledge_base(
    query="用户的问题或关键词",
    umo=event.unified_msg_origin,
    context=self.context,
)
# context_text 为检索到的文本，None 表示无结果
```

### 内置知识库 Tool（LLM 自动调用）

AstrBot 内置了 `KnowledgeBaseQueryTool`（`astr_kb_search`），会在 Agent 模式下自动根据用户问题检索知识库。插件也可以直接注册此 Tool。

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
    # 自动从 session 配置或全局配置读取关联的知识库
    async def call(self, context, **kwargs):
        result = await retrieve_knowledge_base(
            query=kwargs["query"],
            umo=context.context.event.unified_msg_origin,
            context=context.context.context,
        )
        return result or "No relevant knowledge found."
```

### 配置项

知识库相关的配置在 `cmd_config.json` 中的 `provider_settings` 下：
- `default_kb_collection` — 默认知识库名称
- `kb_names` — 全局关联的知识库名称列表
- `kb_final_top_k` — 最终返回文档数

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

### 获取消息平台实例
```python
@filter.command("test")
async def test_(self, event: AstrMessageEvent):
    platform_id = event.get_platform_id()
    platform = self.context.get_platform_inst(platform_id)
```

### 调用 QQ 协议端 API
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

### 获取载入的所有插件
```python
plugins = self.context.get_all_stars()
```

### 获取所有平台实例
```python
from astrbot.api.platform import Platform
platforms = self.context.platform_manager.get_insts()
```
