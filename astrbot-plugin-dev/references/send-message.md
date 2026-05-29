# 消息发送

## 快速回复

```python
@filter.command("helloworld")
async def helloworld(self, event: AstrMessageEvent):
    yield event.plain_result("Hello!")       # 纯文本
    yield event.image_result("path/to/img")  # 图片（本地或 URL）
```

## 链式结果

```python
@filter.command("helloworld")
async def helloworld(self, event: AstrMessageEvent):
    yield event.make_result().message("Hello!").url_image("https://...")
```

## 主动发送

使用 `unified_msg_origin` 在需要时发送：

```python
from astrbot.api.event import MessageChain

@filter.command("helloworld")
async def helloworld(self, event: AstrMessageEvent):
    umo = event.unified_msg_origin
    message_chain = MessageChain().message("Hello!").file_image("path/to/img.jpg")
    await self.context.send_message(umo, message_chain)
```

## 实时发送（钩子内使用）

事件钩子内不能使用 `yield`，应使用 `event.send()`：

```python
@filter.on_waiting_llm_request()
async def on_waiting(self, event: AstrMessageEvent):
    from astrbot.core.message.message_event_result import MessageChain
    import astrbot.api.message_components as Comp
    await event.send(MessageChain([Comp.Plain("🤔 正在思考...")]))
```

## 流式发送

```python
async def my_generator():
    yield MessageChain([Comp.Plain("第一段")])
    await asyncio.sleep(1)
    yield MessageChain([Comp.Plain("第二段")])

@filter.command("stream")
async def stream_demo(self, event: AstrMessageEvent):
    await event.send_streaming(my_generator(), use_fallback=False)
# 目前支持: telegram、qq official 私聊。Fallback 支持 aiocqhttp
```

## 输入中状态

```python
@filter.command("typing")
async def typing_demo(self, event: AstrMessageEvent):
    await event.send_typing()  # 显示"输入中..."
    await asyncio.sleep(3)
    yield event.plain_result("处理完成！")
    await event.stop_typing()
```

## 流式输出 fallback

```python
@filter.command("process")
async def process_demo(self, event: AstrMessageEvent):
    import re
    buffer = "这是一个很长的文本..."
    remaining = await event.process_buffer(buffer, re.compile(r".{10}"))
    # 每 10 个字符发送一段，间隔 1.5s
```

## 表情回应

```python
@filter.command("react")
async def react_demo(self, event: AstrMessageEvent):
    await event.react("👍")  # 添加表情回应
    # 注意：默认实现是发送一个纯文本表情，并非所有平台都支持原生表情回应
```

## 多媒体消息（MessageChain）

```python
import astrbot.api.message_components as Comp

@filter.command("helloworld")
async def helloworld(self, event: AstrMessageEvent):
    chain = [
        Comp.At(qq=event.get_sender_id()),
        Comp.Plain("这是一张图片："),
        Comp.Image.fromURL("https://example.com/image.jpg"),
        Comp.Image.fromFileSystem("path/to/image.jpg"),
        Comp.Plain("还有另一张图片："),
    ]
    yield event.chain_result(chain)
```

### 支持的消息组件
| 组件 | 用法 |
|------|------|
| `Comp.Plain(text)` | 文本 |
| `Comp.At(qq=id)` | @用户 |
| `Comp.Image.fromURL(url)` | 图片（URL） |
| `Comp.Image.fromFileSystem(path)` | 图片（本地） |
| `Comp.Record(file=path, url=path)` | 录音（.wav） |
| `Comp.Video.fromURL(url)` | 视频（URL） |
| `Comp.Video.fromFileSystem(path)` | 视频（本地） |
| `Comp.File(file=path, name=name)` | 文件 |
| `Comp.Face(id=face_id)` | 表情（OneBot） |
| `Comp.Node(uin=id, name=name, content=[...])` | 合并转发节点 |
| `Comp.Reply(id=message_id)` | 引用回复 |

### 提示
- aiocqhttp 会自动对 Plain 消息 strip 尾部空白，可以补零宽空格 `\u200b` 来绕开
