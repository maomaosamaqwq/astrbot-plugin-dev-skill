# AstrBot HTTP API（v4.18.0+）

AstrBot 提供基于 API Key 的 HTTP API，用于程序化访问。

## 快速开始

1. 在 WebUI → 设置中创建 API Key
2. 在请求头中携带 API Key：

```http
Authorization: Bearer abk_xxx
```

或：

```http
X-API-Key: abk_xxx
```

3. 聊天端点需要 `username` 参数：
   - `POST /api/v1/chat`：请求体包含 `username`
   - `GET /api/v1/chat/sessions`：查询参数包含 `username`

## 常用端点

### 发送聊天消息

```http
POST /api/v1/chat
Content-Type: application/json
Authorization: Bearer abk_xxx

{
  "message": "你好",
  "username": "alice",
  "session_id": "optional-uuid"
}
```

返回 SSE 流。`session_id` 省略时由服务端生成 UUID。

### 获取会话列表

```http
GET /api/v1/chat/sessions?username=alice&page=1&page_size=20
Authorization: Bearer abk_xxx
```

### 获取配置文件列表

```http
GET /api/v1/configs
Authorization: Bearer abk_xxx
```

### 上传附件

```http
POST /api/v1/file
Content-Type: multipart/form-data
Authorization: Bearer abk_xxx

file: <文件>
```

### 主动发送消息

```http
POST /api/v1/im/message
Content-Type: application/json
Authorization: Bearer abk_xxx

{
  "umo": "unique_message_origin_string"
}
```

### 获取机器人/平台 ID 列表

```http
GET /api/v1/im/bots
Authorization: Bearer abk_xxx
```

### curl 示例

```bash
curl -N 'http://localhost:6185/api/v1/chat' \
  -H 'Authorization: Bearer abk_xxx' \
  -H 'Content-Type: application/json' \
  -d '{"message":"Hello","username":"alice"}'
```

## 完整 API 参考

交互式文档：https://docs.astrbot.app/scalar.html
