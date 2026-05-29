# AstrBot 插件项目结构

AstrBot 插件的标准目录结构如下：

```
astrbot_plugin_<name>/
├── metadata.yaml        # 必需 - 插件元数据
├── main.py              # 必需 - 插件主入口
├── __init__.py          # 必需 - Python 模块标记
├── _conf_schema.json    # 可选 - 配置定义
├── requirements.txt     # 可选 - Python 依赖
├── logo.png             # 可选 - 插件 Logo (1:1, 256x256)
├── pages/               # 可选 - Dashboard 页面
│   └── <page-name>/
│       └── index.html
├── .astrbot-plugin/     # 可选 - 国际化
│   └── i18n/
│       ├── zh-CN.json
│       └── en-US.json
├── skills/              # 可选 - 自带 Skills
│   └── <skill-name>/
│       └── SKILL.md
└── data/                # 运行时数据，不要提交到 git
```

## metadata.yaml

```yaml
name: astrbot_plugin_<name>
author: <your_name>
version: 0.1.0
description: 插件描述
repo: https://github.com/<user>/<repo>

# 可选字段
display_name: 展示用的名称
short_desc: 一句话描述
astrbot_version: ">=4.16,<5"  # 约束插件版本
support_platforms:              # 声明支持的平台
  - telegram
  - discord
```

### metadata 命名规范
- 推荐以 `astrbot_plugin_` 开头
- 不能包含空格
- 全小写字母
- 不含下划线以外的特殊字符

## StarMetadata 数据结构

插件加载后，AstrBot 会生成 `StarMetadata` 对象：

```python
from dataclasses import dataclass

@dataclass
class StarMetadata:
    name: str | None          # 插件名
    author: str | None        # 插件作者
    desc: str | None          # 插件描述
    short_desc: str | None    # 简短描述
    version: str | None       # 插件版本
    repo: str | None          # 插件仓库地址
    star_cls_type: type | None       # 插件的类类型
    module_path: str | None          # 插件的模块路径
    star_cls: object | None          # 插件的实例
    module: object | None            # 插件的模块对象
    root_dir_name: str | None        # 插件的目录名
    reserved: bool = False           # 是否为 AstrBot 内置
    activated: bool = True           # 是否已被加载
    config: object | None            # 插件配置
    star_handler_full_names: list[str]  # 注册的 Handler 全名列表
    display_name: str | None         # 展示用的名称
    logo_path: str | None            # 插件 Logo 路径
    support_platforms: list[str]     # 支持的平台
    astrbot_version: str | None      # 要求的 AstrBot 版本范围
    i18n: dict                       # 国际化资源
    pages: list[dict]                # 注册的 Pages 元数据
```

可以通过 `self.context.get_all_stars()` 或 `self.context.get_registered_star("plugin_name")` 获取。
