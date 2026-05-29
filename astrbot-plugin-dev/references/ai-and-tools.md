# AI 与 LLM 调用

## 获取当前会话模型 ID（v4.5.7+）

```python
umo = event.unified_msg_origin
provider_id = await self.context.get_current_chat_provider_id(umo=umo)
```

## 调用大模型（v4.5.7+）

```python
llm_resp = await self.context.llm_generate(
    chat_provider_id=provider_id,
    prompt="Hello, world!",
)
# llm_resp.completion_text
```

### 带参数调用

```python
llm_resp = await self.context.llm_generate(
    chat_provider_id=provider_id,
    prompt="描述这张图片",
    image_urls=["https://example.com/image.jpg"],
    audio_urls=["path/to/audio.wav"],
    system_prompt="你是一个描述专家",
    contexts=[...],  # 可传入历史消息
    tools=tool_set,  # 可用工具集
    temperature=0.7,
    max_tokens=1024,
)
```

## 注册 Tool 的两种方式

### 方式一：装饰器 @filter.llm_tool

```python
@filter.llm_tool()
async def get_weather(self, event: AstrMessageEvent, location: str):
    '''获取天气信息。

    Args:
        location(string): 地点
    '''
    resp = self.get_weather_from_api(location)
    yield event.plain_result("天气信息: " + resp)
```

**注意：**
- `Args:` 参数必填，格式为 `参数名(类型): 描述`
- 支持类型：`string`, `number`, `object`, `boolean`, `array`, `array[string]`
- 装饰器会从 docstring 生成参数 schema，无需手动标注类型签名
- 如 name 不传，默认使用函数名

### 方式二：@dataclass + add_llm_tools（高级）

```python
from pydantic import Field
from pydantic.dataclasses import dataclass
from astrbot.core.agent.run_context import ContextWrapper
from astrbot.core.agent.tool import FunctionTool, ToolExecResult
from astrbot.core.astr_agent_context import AstrAgentContext

@dataclass
class BilibiliTool(FunctionTool[AstrAgentContext]):
    name: str = "bilibili_videos"
    description: str = "A tool to fetch Bilibili videos."
    parameters: dict = Field(
        default_factory=lambda: {
            "type": "object",
            "properties": {
                "keywords": {
                    "type": "string",
                    "description": "Keywords to search for Bilibili videos.",
                },
            },
            "required": ["keywords"],
        }
    )

    async def call(self, context: ContextWrapper[AstrAgentContext], **kwargs) -> ToolExecResult:
        return "1. 视频标题：如何使用AstrBot\n视频链接：xxxxxx"
```

**注册到 AstrBot（v4.5.1+）：**
```python
class MyPlugin(Star):
    def __init__(self, context: Context):
        super().__init__(context)
        self.context.add_llm_tools(BilibiliTool(), SecondTool(), ...)
```

### 工具注册对比

| 方式 | 适用场景 | 需要注意 |
|------|----------|----------|
| `@filter.llm_tool()` | 简单工具，自动注册 LLM | 依赖 docstring 类型标注 |
| `@dataclass` + `add_llm_tools()` | 复杂工具，需手动 schema | 手动定义 parameters |
| `context.add_llm_tools(*tools)` | 动态注册 | 支持在 `__init__` 中注册 |

## 运行 Agent（v4.5.7+）

```python
from astrbot.core.agent.tool import ToolSet

llm_resp = await self.context.tool_loop_agent(
    event=event,
    chat_provider_id=prov_id,
    prompt="帮我搜索 bilibili 上关于 AstrBot 的最新视频",
    tools=ToolSet([BilibiliTool()]),
    max_steps=30,
    tool_call_timeout=60,
)
# llm_resp.completion_text
```

### 流式输出

```python
llm_resp = await self.context.tool_loop_agent(
    event=event,
    chat_provider_id=prov_id,
    prompt="请写一篇短文",
    stream=True,  # 开启流式输出
)
```

### 自定义 Agent Hooks

```python
from astrbot.core.agent.hooks import BaseAgentRunHooks

class MyHooks(BaseAgentRunHooks):
    async def on_llm_start(self, run_context, request):
        print(f"LLM 开始请求: {request.prompt}")
    
    async def on_tool_call(self, run_context, tool_name, tool_args):
        print(f"调用工具: {tool_name}")

llm_resp = await self.context.tool_loop_agent(
    event=event,
    chat_provider_id=prov_id,
    prompt="帮我查天气",
    tools=ToolSet([weather_tool]),
    agent_hooks=MyHooks(),
)
```

## Multi-Agent（agent-as-tool）

把 Agent 本身也作为一个 FunctionTool，在其 `call` 方法内部调用 `tool_loop_agent`：

```python
@dataclass
class SubAgent1(FunctionTool[AstrAgentContext]):
    name: str = "subagent1_name"
    description: str = "subagent1_description"
    parameters: dict = Field(
        default_factory=lambda: {
            "type": "object",
            "properties": {
                "query": {
                    "type": "string",
                    "description": "The query to call the sub-agent with.",
                },
            },
            "required": ["query"],
        }
    )

    async def call(self, context: ContextWrapper[AstrAgentContext], **kwargs) -> ToolExecResult:
        ctx = context.context.context
        event = context.context.event
        llm_resp = await ctx.tool_loop_agent(
            event=event,
            chat_provider_id=await ctx.get_current_chat_provider_id(event.unified_msg_origin),
            prompt=kwargs["query"],
            tools=ToolSet([WeatherTool()]),
            max_steps=30,
        )
        return llm_resp.completion_text
```

## @register_agent（已弃用）

`from astrbot.api import agent` 可以注册 Agent，实际上是将 Agent 封装为 `HandoffTool`：

```python
from astrbot.api import agent

@agent(name="search_agent", instruction="搜索信息", tools=["web_search"])
async def search_agent_handler():
    """搜索 Agent 的处理逻辑"""
    pass
```

> ⚠️ **已弃用**，推荐直接用 `tool_loop_agent` + 自定义 Multi-Agent 实现。该功能仍存在于源码中但可能在未来版本移除。

## 对话管理

```python
from astrbot.core.agent.message import AssistantMessageSegment, UserMessageSegment, TextPart

conv_mgr = self.context.conversation_manager
curr_cid = await conv_mgr.get_curr_conversation_id(event.unified_msg_origin)

# 获取对话
conversation = await conv_mgr.get_conversation(event.unified_msg_origin, curr_cid)

# 新建对话
new_cid = await conv_mgr.new_conversation(event.unified_msg_origin)

# 切换对话
await conv_mgr.switch_conversation(event.unified_msg_origin, new_cid)

# 添加消息
user_msg = UserMessageSegment(content=[TextPart(text="hi")])
llm_resp = await self.context.llm_generate(chat_provider_id=provider_id, contexts=[user_msg])
await conv_mgr.add_message_pair(
    cid=curr_cid,
    user_message=user_msg,
    assistant_message=AssistantMessageSegment(content=[TextPart(text=llm_resp.completion_text)]),
)

# 指定 conversation 参数进行 LLM 请求（结果自动记录到对话历史）
yield event.request_llm(prompt="hi", conversation=conversation_obj)

# 删除对话
await conv_mgr.delete_conversation(event.unified_msg_origin, conversation_id=None)
```

## 人格设定管理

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
    tools=None,  # None=全部启用, []=禁用全部
)

# 更新人格
await persona_mgr.update_persona(
    persona_id="my_persona",
    system_prompt="新的提示词",
)

# 删除人格
await persona_mgr.delete_persona("my_persona")
```

## Provider 操作（注册、获取）

```python
# 注册 Provider
context.register_provider(my_provider_instance)

# 获取所有 Provider
context.get_all_providers()

# 通过 ID 获取 Provider
provider = context.get_provider_by_id("provider_id")
```
