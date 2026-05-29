# 使用 Pages（Dashboard）

## 目录结构

```
astrbot_plugin_<name>/
└── pages/
    ├── dashboard/
    │   ├── index.html
    │   ├── app.js
    │   └── style.css
    └── settings/
        └── index.html
```

AstrBot 会扫描 `pages/<page_name>/index.html`，没有 index.html 的目录会被忽略。

## 注册后端 API

前端调用 bridge API 时，实际转发到 `/api/plug/<plugin_name>/<endpoint>`。

```python
from quart import jsonify

PLUGIN_NAME = "astrbot_plugin_page_demo"

class MyPlugin(Star):
    def __init__(self, context: Context):
        super().__init__(context)
        context.register_web_api(
            f"/{PLUGIN_NAME}/ping",
            self.page_ping,
            ["GET"],
            "Page ping",
        )
        # 也可注册多个 endpoint
        context.register_web_api(
            f"/{PLUGIN_NAME}/settings/save",
            self.save_settings,
            ["POST"],
            "Save settings",
        )

    async def page_ping(self):
        return jsonify({"message": "pong"})

    async def save_settings(self, request):
        data = await request.get_json()
        return jsonify({"status": "ok"})
```

### register_web_api 完整签名

```python
context.register_web_api(
    route: str,           # API 路由路径
    view_handler,         # 异步视图处理函数
    methods: list[str],   # HTTP 方法列表
    desc: str,            # API 描述
)
```

## Bridge API（前端）

### 初始化
```js
const bridge = window.AstrBotPluginPage;
const context = await bridge.ready();
// context 包含: { pluginName, displayName, pageName, pageTitle, locale, i18n }
```

### 方法

| 方法 | 说明 |
|------|------|
| `ready()` | 等待 bridge 就绪，返回 context |
| `getContext()` | 获取当前上下文 |
| `getLocale()` | 获取 WebUI 语言 |
| `getI18n()` | 获取完整 i18n 资源 |
| `t(key, fallback)` | 从 i18n 取文案 |
| `onContext(handler)` | 监听上下文变化（如语言切换） |
| `apiGet(endpoint, params)` | GET 请求 |
| `apiPost(endpoint, body)` | POST 请求 |
| `upload(endpoint, file)` | 文件上传 |
| `download(endpoint, params, filename)` | 文件下载 |
| `subscribeSSE(endpoint, handlers, params)` | 订阅 SSE |
| `unsubscribeSSE(id)` | 取消 SSE 订阅 |

### 示例
```js
// 响应式渲染（支持语言切换）
function render() {
    document.title = bridge.t("pages.dashboard.title", "Dashboard");
    document.getElementById("heading").textContent = bridge.t(
        "pages.dashboard.heading", "Plugin Page"
    );
}

await bridge.ready();
render();
bridge.onContext(render);

// API 调用
const result = await bridge.apiGet("ping");
await bridge.apiPost("settings/save", { enabled: true });

// 文件上传
const file = document.querySelector("input[type=file]").files[0];
await bridge.upload("files/import", file);

// 下载
await bridge.download("files/export", { format: "json" }, "export.json");

// SSE
const sid = await bridge.subscribeSSE("events", {
    onMessage(event) {
        console.log(event.parsed);
    },
}, { topic: "logs" });
```

## endpoint 写法
- 直接写 `"stats"`, `"settings/save"`, `"files/export"`
- 不需要前缀 `/`，bridge 会自动拼接到正确的 API 路径

## 安全约定
- Page 运行在 iframe 中，权限为 `allow-scripts allow-forms allow-downloads`
- 不能访问 Dashboard 的 cookies、LocalStorage 或同源 DOM
- 资源响应要求正确的 CSP 头

## 提示
- 新增/删除 Page 目录需要重载插件
- 修改 pages/ 下静态资源需刷新 Page
- 确认 `pages/<name>/index.html` 是否存在，不存在也会被忽略
