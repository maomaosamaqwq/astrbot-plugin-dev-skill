# 消息事件与指令

## AstrMessageEvent

消息事件对象，包含消息、发送者、平台等信息。

### 核心属性
- `event.message_str` — 消息文本
- `event.message_obj` — AstrBotMessage 对象
- `event.unified_msg_origin` — 会话唯一 ID
- `event.session` — MessageSession 对象
- `event.is_wake` — 是否为唤醒事件
- `event.call_llm` — 是否调用默认 LLM
- `event.role` — 用户角色（"admin" 或 "member"）
- `event.created_at` — 事件创建时间（Unix timestamp）
- `event.trace` / `event.span` — TraceSpan 追踪对象

### 基本 getter
- `event.get_sender_name()` — 获取发送者昵称
- `event.get_sender_id()` — 获取发送者 ID
- `event.get_group_id()` — 获取群组 ID，私聊为空
- `event.get_platform_id()` — 平台唯一 ID
- `event.get_platform_name()` — 平台名称
- `event.get_message_str()` — 获取消息文本
- `event.get_session_id()` — 获取会话 ID
- `event.get_self_id()` — 获取机器人自身 ID

### 消息内容方法
- `event.get_message_outline()` — 获取消息概要（替换 [图片] 等占位符）
- `event.get_messages()` — 获取完整消息链（`list[BaseMessageComponent]`）
- `event.get_message_type()` — 获取消息类型

### 事件控制
- `event.stop_event()` — 停止事件传播
- `event.continue_event()` — 继续事件传播
- `event.is_stopped()` — 检查事件是否已停止
- `event.should_call_llm(bool)` — 控制是否触发默认 LLM 请求
- `event.clear_result()` — 清除事件结果

### 附加数据
- `event.set_extra(key, value)` — 设置事件级附加数据
- `event.get_extra(key=None, default=None)` — 获取附加数据（key=None 返回全部）
- `event.clear_extra()` — 清除所有附加数据

### LLM 请求
- `event.request_llm(prompt, tool_set=None, image_urls=None, audio_urls=None, conversation=None, ...)` — 创建 LLM 请求，支持 `conversation` 参数指定对话上下文

### 结果构造
- `event.make_result()` — 创建空 MessageEventResult（链式调用）
- `event.plain_result(text)` — 创建纯文本结果
- `event.image_result(url_or_path)` — 创建图片结果
- `event.chain_result(chain)` — 创建消息链结果

### 实时交互
- `event.send(message_chain)` — 立即发送消息
- `event.send_streaming(generator, use_fallback=False)` — 流式发送消息
- `event.send_typing()` — 发送"输入中"状态
- `event.stop_typing()` — 停止"输入中"状态
- `event.process_buffer(buffer, pattern)` — 流式输出 fallback（按正则分割发送）
- `event.react(emoji)` — 对消息添加表情回应
- `event.set_result(result)` — 设置事件结果

### 临时文件管理
- `event.track_temporary_local_file(path)` — 追踪临时文件
- `event.cleanup_temporary_local_files()` — 清理临时文件

### 判断方法
- `event.is_private_chat()` — 判断是否私聊
- `event.is_admin()` — 判断是否管理员
- `event.is_wake_up()` — 判断是否为唤醒事件

## 指令注册

### 基本指令
```python
from astrbot.api.event import filter, AstrMessageEvent

@filter.command("helloworld")
async def helloworld(self, event: AstrMessageEvent):
    '''问候 hello world 指令'''  # 描述会被提取
    yield event.plain_result(f"Hello, {event.get_sender_name()}!")
```

### 带参指令
```python
@filter.command("add")
async def add(self, event: AstrMessageEvent, a: int, b: int):
    # /add 1 2 -> 结果: 3
    yield event.plain_result(f"结果: {a + b}")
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
    yield event.plain_result(f"结果: {a + b}")

# 嵌套指令组
@math.group("calc")
def calc():
    pass

@calc.command("sub")
async def sub(self, event: AstrMessageEvent, a: int, b: int):
    yield event.plain_result(f"结果: {a - b}")
```

## 事件类型过滤

```python
from astrbot.api.event import filter, EventMessageType, PlatformAdapterType, PermissionType

# 所有消息
@filter.event_message_type(EventMessageType.ALL)

# 只监听私聊
@filter.event_message_type(EventMessageType.PRIVATE_MESSAGE)

# 只监听群聊
@filter.event_message_type(EventMessageType.GROUP_MESSAGE)

# 只监听指定平台
@filter.platform_adapter_type(PlatformAdapterType.AIOCQHTTP | PlatformAdapterType.QQOFFICIAL)

# 管理员指令
@filter.permission_type(PermissionType.ADMIN)
@filter.command("test")
async def test(self, event: AstrMessageEvent):
    pass
```

## 正则匹配（v4.x）

`@filter.regex()` 不受 `wake_prefix` 制约，直接监听所有匹配的消息：

```python
@filter.regex(r"\d{4,}")
async def on_number(self, event: AstrMessageEvent):
    yield event.plain_result(f"检测到数字: {event.message_str}")
```

## 自定义过滤器（v4.x）

通过继承 `CustomFilter` 实现自定义匹配逻辑，支持 AND/OR 组合：

```python
from astrbot.api.event.filter import CustomFilter
from astrbot.core.config import AstrBotConfig
from astrbot.core.platform.astr_message_event import AstrMessageEvent

class MyFilter(CustomFilter):
    def filter(self, event: AstrMessageEvent, cfg: AstrBotConfig) -> bool:
        return "关键字" in event.get_message_str()

# 使用
@filter.custom_filter(MyFilter)
@filter.command("test")
async def test(self, event: AstrMessageEvent):
    pass

# AND 逻辑：多个装饰器叠加
@filter.command("helloworld")
@filter.event_message_type(EventMessageType.PRIVATE_MESSAGE)
async def helloworld(self, event: AstrMessageEvent):
    yield event.plain_result("你好")

# OR 逻辑：自定义 Filter 支持 | 操作符
@filter.custom_filter(FilterA | FilterB)
async def handler(self, event: AstrMessageEvent):
    pass
```

## 事件钩子

### on_astrbot_loaded — Bot 初始化完毕
```python
@filter.on_astrbot_loaded()
async def on_astrbot_loaded(self):
    print("AstrBot 初始化完毕")
```

### on_platform_loaded — 平台加载完成
```python
@filter.on_platform_loaded()
async def on_platform_loaded(self, event: AstrMessageEvent, platform_meta):
    '''平台适配器加载完成时触发'''
    print(f"平台 {platform_meta.name} 加载完成")
```

### on_plugin_loaded — 插件加载完成
```python
@filter.on_plugin_loaded()
async def on_plugin_loaded(self, metadata):
    '''插件加载完成时触发，可获取插件元数据'''
    print(f"插件 {metadata.name} 加载完成")
```

### on_plugin_unloaded — 插件卸载完成
```python
@filter.on_plugin_unloaded()
async def on_plugin_unloaded(self, metadata):
    '''插件卸载完成时触发'''
    print(f"插件 {metadata.name} 卸载完成")
```

### on_plugin_error — 插件处理异常
```python
@filter.on_plugin_error()
async def on_plugin_error(self, event: AstrMessageEvent, plugin_name: str,
                          handler_name: str, error: Exception, traceback_text: str):
    '''插件处理消息异常时触发，可屏蔽默认报错

    在此 hook 中调用 event.stop_event() 可阻止默认错误提示，
    由插件决定是否转发到其他会话。
    '''
    print(f"插件 {plugin_name} 的 {handler_name} 出错: {error}")
```

### on_waiting_llm_request — 等待 LLM 响应前
```python
@filter.on_waiting_llm_request()
async def on_waiting_llm(self, event: AstrMessageEvent):
    '''消息确认要调用 LLM 但尚未开始排队时触发
    适合发送 "正在思考..." 给用户。
    '''
    await event.send("🤔 正在思考...")
```

### on_llm_request — LLM 请求前修改请求
```python
from astrbot.api.provider import ProviderRequest
from astrbot.core.agent.message import TextPart

@filter.on_llm_request()
async def my_custom_hook_1(self, event: AstrMessageEvent, req: ProviderRequest):
    req.system_prompt += "你是一只猫..."
    req.extra_user_content_parts.append(
        TextPart(text="<dynamic_context>当前时间：...</dynamic_context>")
    )
```

### on_llm_response — LLM 响应后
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
    print("Agent 开始执行")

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
@filter.permission_type(PermissionType.ADMIN)
async def helloworld(self, event: AstrMessageEvent):
    yield event.plain_result("你好管理员！")
```
