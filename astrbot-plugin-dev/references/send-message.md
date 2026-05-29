# 消息发送

## 被动回复

```python
@filter.command("helloworld")
async def helloworld(self, event: AstrMessageEvent):
    yield event.plain_result("Hello!")       # 纯文本
    yield event.image_result("path/to/img")  # 图片（本地或 URL）
```

## 主动消息

保存 `unified_msg_origin` 后在需要时发送：

```python
from astrbot.api.event import MessageChain

@filter.command("helloworld")
async def helloworld(self, event: AstrMessageEvent):
    umo = event.unified_msg_origin
    message_chain = MessageChain().message("Hello!").file_image("path/to/img.jpg")
    await self.context.send_message(umo, message_chain)
```

## 富媒体消息（MessageChain）

```python
import astrbot.api.message_components as Comp

@filter.command("helloworld")
async def helloworld(self, event: AstrMessageEvent):
    chain = [
        Comp.At(qq=event.get_sender_id()),
        Comp.Plain("来看这个图："),
        Comp.Image.fromURL("https://example.com/image.jpg"),
        Comp.Image.fromFileSystem("path/to/image.jpg"),
        Comp.Plain("这是一个图片。"),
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
| `Comp.Record(file=path, url=path)` | 语音（wav） |
| `Comp.Video.fromURL(url)` | 视频（URL） |
| `Comp.Video.fromFileSystem(path)` | 视频（本地） |
| `Comp.File(file=path, name=name)` | 文件 |
| `Comp.Face(id=face_id)` | 表情（OneBot） |
| `Comp.Node(uin=id, name=name, content=[...])` | 合并转发节点 |

### 提示
- aiocqhttp 适配器中 Plain 消息会 strip 首尾空白，可用零宽空格 `\u200b` 解决
