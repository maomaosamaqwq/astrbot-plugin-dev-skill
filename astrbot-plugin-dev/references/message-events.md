# 消息事件与指令

## AstrMessageEvent

消息事件对象，包含消息发送者、内容等信息。

### 关键属性
- `event.message_str` — 消息纯文本
- `event.message_obj` — AstrBotMessage 对象
- `event.unified_msg_origin` — 会话唯一 ID
- `event.get_sender_name()` — 发送者名称
- `event.get_sender_id()` — 发送者 ID
- `event.get_group_id()` — 群组 ID（私聊为空）
- `event.get_platform_id()` — 平台 ID
- `event.get_platform_name()` — 平台名称

### 事件控制
- `event.stop_event()` — 停止事件传播

## 指令注册

### 基本指令
```python
from astrbot.api.event import filter, AstrMessageEvent

@filter.command("helloworld")
async def helloworld(self, event: AstrMessageEvent):
    '''这是 hello world 指令'''  # 描述会被解析
    yield event.plain_result(f"Hello, {event.get_sender_name()}!")
```

### 带参指令
```python
@filter.command("add")
async def add(self, event: AstrMessageEvent, a: int, b: int):
    # /add 1 2 -> 结果是: 3
    yield event.plain_result(f"结果是: {a + b}")
```

### 指令别名（v3.4.28+）
```python
@filter.command("help", alias={'帮助', 'helpme'})
async def help(self, event: AstrMessageEvent):
    yield event.plain_result("帮助信息")
```

### 指令组
```python
@filter.command_group("math")
def math():
    pass

@math.command("add")
async def add(self, event: AstrMessageEvent, a: int, b: int):
    yield event.plain_result(f"结果是: {a + b}")

# 嵌套指令组
@math.group("calc")
def calc():
    pass

@calc.command("sub")
async def sub(self, event: AstrMessageEvent, a: int, b: int):
    yield event.plain_result(f"结果是: {a - b}")
```

## 事件类型过滤

```python
from astrbot.api.event import filter, EventMessageType, PlatformAdapterType, PermissionType

# 接收所有消息
@filter.event_message_type(EventMessageType.ALL)

# 只接收私聊
@filter.event_message_type(EventMessageType.PRIVATE_MESSAGE)

# 只接收群聊
@filter.event_message_type(EventMessageType.GROUP_MESSAGE)

# 只接收指定平台
@filter.platform_adapter_type(PlatformAdapterType.AIOCQHTTP | PlatformAdapterType.QQOFFICIAL)

# 管理员指令
@filter.permission_type(PermissionType.ADMIN)
@filter.command("test")
async def test(self, event: AstrMessageEvent):
    pass
```

## 事件钩子

### on_astrbot_loaded — Bot 初始化完成
```python
@filter.on_astrboloaded()
async def on_astrbot_loaded(self):
    print("AstrBot 初始化完成")
```

### on_llm_request — LLM 请求前（修改请求）
```python
from astrbot.api.provider import ProviderRequest
from astrbot.core.agent.message import TextPart

@filter.on_llm_request()
async def my_custom_hook_1(self, event: AstrMessageEvent, req: ProviderRequest):
    req.extra_user_content_parts.append(
        TextPart(text="<dynamic_context>当前时间：...</dynamic_context>")
    )
```

### on_llm_response — LLM 请求完成
```python
from astrbot.api.provider import LLMResponse

@filter.on_llm_response()
async def on_llm_resp(self, event: AstrMessageEvent, resp: LLMResponse):
    print(resp)
```

### on_agent_begin / on_agent_done — Agent 生命周期（v4.23.1+）
```python
from astrbot.core.agent.run_context import ContextWrapper
from astrbot.core.astr_agent_context import AstrAgentContext

@filter.on_agent_begin()
async def on_agent_begin(self, event: AstrMessageEvent, run_context: ContextWrapper[AstrAgentContext]):
    print("Agent 开始运行")

@filter.on_agent_done()
async def on_agent_done(self, event: AstrMessageEvent, run_context: ContextWrapper[AstrAgentContext], resp: LLMResponse):
    print(resp)
```

### on_using_llm_tool / on_llm_tool_respond — 工具调用（v4.23.1+）
```python
from astrbot.core.agent.tool import FunctionTool

@filter.on_using_llm_tool()
async def on_using_llm_tool(self, event: AstrMessageEvent, tool: FunctionTool, tool_args: dict | None):
    print(tool.name, tool_args)

@filter.on_llm_tool_respond()
async def on_llm_tool_respond(self, event: AstrMessageEvent, tool: FunctionTool, tool_args: dict | None, tool_result):
    print(tool.name, tool_args, tool_result)
```

### on_decorating_result — 发送消息前
```python
import astrbot.api.message_components as Comp

@filter.on_decorating_result()
async def on_decorating_result(self, event: AstrMessageEvent):
    result = event.get_result()
    result.chain.append(Comp.Plain("!"))
```

### after_message_sent — 发送消息后
```python
@filter.after_message_sent()
async def after_message_sent(self, event: AstrMessageEvent):
    pass
```

## 优先级

```python
@filter.command("helloworld", priority=1)  # 默认 0，越大越优先
```

## 同时使用多个过滤器（AND 逻辑）

```python
@filter.command("helloworld")
@filter.event_message_type(EventMessageType.PRIVATE_MESSAGE)
async def helloworld(self, event: AstrMessageEvent):
    yield event.plain_result("你好！")
```
