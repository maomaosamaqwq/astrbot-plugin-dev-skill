# AstrBot 插件项目结构

AstrBot 插件的标准目录结构如下：

```
astrbot_plugin_<name>/
├── metadata.yaml        # 必需 - 插件元数据
├── main.py              # 必需 - 插件主代码
├── __init__.py          # 必需 - Python 包标志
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
└── data/                # 运行时数据（不要提交到 git）
```

## metadata.yaml

```yaml
name: astrbot_plugin_<name>
author: <your_name>
version: 0.1.0
description: 插件描述
repo: https://github.com/<user>/<repo>

# 可选字段
display_name: 插件展示名
short_desc: 一句话短描述
astrbot_version: ">=4.16,<5"  # 约束兼容版本
support_platforms:              # 声明支持平台
  - telegram
  - discord
```

### metadata 命名规则
- 推荐以 `astrbot_plugin_` 开头
- 不能包含空格
- 全小写字母
- 尽量简短
