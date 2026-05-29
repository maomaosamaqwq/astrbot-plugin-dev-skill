# AstrBot 配置文件说明

## cmd_config.json

位于 `data/cmd_config.json`，包含 AstrBot 的所有配置。

### 配置获取（在插件中）

```python
# 获取默认全局配置
config = self.context.get_config()

# 获取指定会话的配置
session_config = self.context.get_config(umo=event.unified_msg_origin)

# 读取配置项
value = config.get("key", default=None)
```

### 主要配置分段

#### provider_settings
模型提供者相关配置，包括：
- `default_kb_collection` — 默认知识库名称
- `kb_names` — 全局关联的知识库名称列表
- `kb_final_top_k` — 最终返回的条数

#### platform_settings
平台适配器相关配置。

#### 全局设置
主要包括 wake_prefix、管理员列表等。

详细的配置字段请参考 AstrBot 官方文档或查看 `cmd_config.json` 文件内容。
