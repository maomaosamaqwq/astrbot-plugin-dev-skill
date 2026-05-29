# 编写平台适配器

AstrBot 支持以插件形式编写平台适配器。

## 注册

```python
from astrbot.api.platform import register_platform_adapter

@register_platform_adapter("my_platform", "我的平台")
class MyPlatformAdapter(Platform):
    # 实现 Platform 抽象方法
    pass
```

## Platform 基本结构

```python
from astrbot.api.platform import Platform, AstrMessageEvent, AstrBotMessage

class MyPlatform(Platform):
    async def send_by_session(self, session, message_chain):
        """根据会话发送消息"""
        pass
    
    async def send_message(self, message: AstrBotMessage):
        """发送消息"""
        pass
```

详细的平台适配器编写指南请参考 AstrBot 官方文档。
