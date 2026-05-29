# AstrBot HTTP API

> v4.18.0+ 提供基于 API Key 的 REST API。

## 配置
在 `cmd_config.json` 中启用并设置 API Key：
```json
{
    "http_api": {
        "enabled": true,
        "api_key": "your-api-key"
    }
}
```

## 端点

- `GET /api/` — API 信息
- `POST /api/send` — 发送消息
- 其他端点请参考 AstrBot 官方文档

所有请求需要在 Header 中携带 `Authorization: Bearer <api_key>`。
