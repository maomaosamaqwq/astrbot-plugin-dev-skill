# AI 与 LLM 工具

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

## 定义 Tool 的两种方式

### 方式一：注解装饰器 @filter.llm_tool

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
- `Args:` 段必需，格式为 `参数名(类型): 描述`
- 支持类型：`string`, `number`, `object`, `boolean`, `array`, `array[string]`
- 装饰器会解析 docstring 生成参数 schema，不会读函数签名注解
- 如果 name 不填，默认使用函数名

### 方式二：@dataclass + add_llm_tools（更灵活）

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

## 调用 Agent（v4.5.7+）

```python
from astrbot.core.agent.tool import ToolSet

llm_resp = await self.context.tool_loop_agent(
    event=event,
    chat_provider_id=prov_id,
    prompt="搜索一下 bilibili 上关于 AstrBot 的相关视频。",
    tools=ToolSet([BilibiliTool()]),
    max_steps=30,
    tool_call_timeout=60,
)
# llm_resp.completion_text
```

## Multi-Agent（agent-as-tool）

子 Agent 本身也是一个 FunctionTool，在其 `call` 方法内部调用 `tool_loop_agent`：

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

## 对话管理器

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

# 删除对话
await conv_mgr.delete_conversation(event.unified_msg_origin, conversation_id=None)
```

## 人格设定管理器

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
    tools=None,  # None=全部工具, []=禁用全部
)

# 更新人格
await persona_mgr.update_persona(
    persona_id="my_persona",
    system_prompt="新的提示词",
)

# 删除人格
await persona_mgr.delete_persona("my_persona")
```
