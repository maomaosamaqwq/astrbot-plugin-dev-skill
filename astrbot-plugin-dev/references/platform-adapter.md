# 开发平台适配器

AstrBot 支持以插件形式接入平台适配器，可自行接入如飞书、钉钉、B站私信、Minecraft 等平台。

## 基本结构

在插件目录下创建两个文件：
- `<name>_platform_adapter.py` — 平台适配器实现
- `<name>_platform_event.py` — 平台事件定义

## 平台适配器

### 注册与基类

```python
from astrbot.api.platform import Platform, AstrBotMessage, MessageMember, PlatformMetadata, MessageType
from astrbot.api.event import MessageChain
from astrbot.api.message_components import Plain, Image, Record
from astrbot.core.platform.astr_message_event import MessageSesion
from astrbot.api.platform import register_platform_adapter

@register_platform_adapter("fake", "fake 适配器", default_config_tmpl={
    "token": "your_token",
    "username": "bot_username"
})
class FakePlatformAdapter(Platform):

    def __init__(self, platform_config: dict, platform_settings: dict, event_queue: asyncio.Queue) -> None:
        super().__init__(event_queue)
        self.config = platform_config    # 用户填写的配置
        self.settings = platform_settings  # 平台设置

    async def send_by_session(self, session: MessageSesion, message_chain: MessageChain):
        """必须实现：发送消息"""
        await super().send_by_session(session, message_chain)

    def meta(self) -> PlatformMetadata:
        """必须实现：返回平台元信息"""
        return PlatformMetadata("fake", "fake 适配器")

    async def run(self):
        """必须实现：主循环，持续监听消息"""

        async def on_received(data):
            abm = await self.convert_message(data=data)  # 转为 AstrBotMessage
            await self.handle_msg(abm)

        # 初始化平台客户端
        self.client = FakeClient(self.config['token'], self.config['username'])
        self.client.on_message_received = on_received
        await self.client.start_polling()

    async def convert_message(self, data: dict) -> AstrBotMessage:
        """将平台原生消息转为 AstrBotMessage"""
        abm = AstrBotMessage()
        abm.type = MessageType.GROUP_MESSAGE  # 或 FRIEND_MESSAGE
        abm.group_id = data['group_id']
        abm.message_str = data['content']
        abm.sender = MessageMember(user_id=data['userid'], nickname=data['username'])
        abm.message = [Plain(text=data['content'])]
        abm.raw_message = data
        abm.self_id = data['bot_id']
        abm.session_id = data['userid']
        abm.message_id = data['message_id']
        return abm

    async def handle_msg(self, message: AstrBotMessage):
        """分发消息到 AstrBot 事件系统"""
        message_event = FakePlatformEvent(
            message_str=message.message_str,
            message_obj=message,
            platform_meta=self.meta(),
            session_id=message.session_id,
            client=self.client
        )
        self.commit_event(message_event)
```

### 参数说明

- `register_platform_adapter(name, desc, default_config_tmpl)` — 注册适配器，name 用于 metadata.yaml 中的 `support_platforms`
- `platform_config` — 用户在管理面板填写的配置
- `platform_settings` — `cmd_config.json` 中的 `platform_settings`
- `send_by_session()` — 必须实现，处理消息发送
- `convert_message()` — 将平台原生数据转为 `AstrBotMessage`
- `handle_msg()` — 创建平台事件并提交到事件队列
- `commit_event()` — 提交事件到 AstrBot 事件循环

## 平台事件

```python
from astrbot.api.event import AstrMessageEvent, MessageChain
from astrbot.api.platform import AstrBotMessage, PlatformMetadata
from astrbot.api.message_components import Plain, Image
from astrbot.core.utils.io import download_image_by_url

class FakePlatformEvent(AstrMessageEvent):
    def __init__(self, message_str, message_obj, platform_meta, session_id, client):
        super().__init__(message_str, message_obj, platform_meta, session_id)
        self.client = client

    async def send(self, message: MessageChain):
        """必须实现：根据消息链组件发送不同类型的消息"""
        for i in message.chain:
            if isinstance(i, Plain):
                await self.client.send_text(to=self.get_sender_id(), message=i.text)
            elif isinstance(i, Image):
                img_url = i.file
                if img_url.startswith("file:///"):
                    img_path = img_url[8:]
                elif i.file and i.file.startswith("http"):
                    img_path = await download_image_by_url(i.file)
                else:
                    img_path = img_url
                await self.client.send_image(to=self.get_sender_id(), image_path=img_path)
        await super().send(message)
```

## 在 main.py 中导入

```python
from astrbot.api.star import Context, Star

class MyPlugin(Star):
    def __init__(self, context: Context):
        from .fake_platform_adapter import FakePlatformAdapter  # noqa
```

`@register_platform_adapter` 装饰器会自动注册适配器，导入即可生效。
