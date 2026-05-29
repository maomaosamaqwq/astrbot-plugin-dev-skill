# 插件配置

## 配置定义（_conf_schema.json）

在插件目录下创建 `_conf_schema.json` 文件定义配置 Schema：

```json
{
    "token": {
        "description": "Bot Token",
        "type": "string",
        "hint": "这是提示信息",
        "obvious_hint": true,
        "default": ""
    },
    "enabled": {
        "description": "是否启用",
        "type": "bool",
        "default": true
    },
    "mode": {
        "description": "模式",
        "type": "string",
        "options": ["fast", "safe"],
        "labels": ["快速", "安全"],
        "default": "fast"
    },
    "nested_config": {
        "description": "嵌套配置",
        "type": "object",
        "hint": "xxxx",
        "items": {
            "name": {
                "description": "名称",
                "type": "string",
                "hint": "xxxx"
            },
            "count": {
                "description": "数量",
                "type": "int",
                "default": 123
            }
        }
    },
    "items_list": {
        "type": "list",
        "description": "列表",
        "default": []
    },
    "files": {
        "type": "file",
        "description": "上传文件",
        "default": [],
        "file_types": ["pdf", "docx"]
    },
    "dict_config": {
        "description": "自定义请求体参数",
        "type": "dict",
        "items": {},
        "template_schema": {
            "temperature": {
                "name": "Temperature",
                "description": "温度参数",
                "type": "float",
                "default": 0.6,
                "slider": {"min": 0, "max": 2, "step": 0.1}
            }
        }
    },
    "template_list_field": {
        "type": "template_list",
        "description": "模板列表",
        "templates": {
            "template_1": {
                "name": "Template One",
                "items": {
                    "attr_a": {
                        "description": "Attribute A",
                        "type": "int",
                        "default": 10
                    }
                }
            }
        }
    }
}
```

### 类型支持
| type | 说明 |
|------|------|
| `string` | 字符串 |
| `text` | 大文本（textarea 组件） |
| `int` | 整数 |
| `float` | 浮点数 |
| `bool` | 布尔值 |
| `object` | 嵌套对象（需要 `items`） |
| `list` | 列表 |
| `dict` | 字典（v4.13.0：支持 `template_schema`） |
| `file` | 文件上传（v4.13.0：需要 `file_types`） |
| `template_list` | 模板列表（v4.10.4） |

### _special 字段（v4.0.0+）

```json
{
    "provider": {
        "description": "选择模型提供商",
        "type": "string",
        "_special": "select_provider",
        "default": ""
    },
    "persona": {
        "description": "选择人格",
        "type": "string",
        "_special": "select_persona",
        "default": ""
    },
    "knowledgebase": {
        "description": "选择知识库",
        "type": "list",
        "default": [],
        "_special": "select_knowledgebase"
    }
}
```

## 在代码中使用配置

```python
from astrbot.api import AstrBotConfig

class ConfigPlugin(Star):
    def __init__(self, context: Context, config: AstrBotConfig):
        super().__init__(context)
        self.config = config
        print(self.config["token"])

        # 保存配置
        # self.config.save_config()
```

配置会自动存储在 `data/config/<plugin_name>_config.json`。
