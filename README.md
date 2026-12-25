# 桌舱插件与应用市场仓库（zhuocang-plugins）

本仓库是 **桌舱（Desktop Cabin）** 官方专属的公开清单仓库，用于统一托管与在线热更新：

1. **应用市场精选项目清单**：[`market/apps.json`](market/apps.json)
   - 客户端打开「应用市场」时自动拉取并合并展示，无需发版即可随时增删推荐开源项目。
2. **灵动岛插件目录**：[`island/plugins.json`](island/plugins.json)
   - 维护灵动岛全部 3 档 22 个官方模块元数据及后续可扩展在线卡片声明。

## 目录结构

```text
zhuocang-plugins/
├── README.md
├── market/
│   └── apps.json          # 应用市场项目列表（GitHub 仓库 / 描述 / 许可证 / 分类）
└── island/
    └── plugins.json       # 灵动岛插件目录（ID / 档位 / 名称 / 描述 / 版本）
```

## 维护方式

- **新增应用市场项目**：编辑 `market/apps.json`，向 `apps` 数组追加 `repository`（`owner/repo`）、`description`、`license`、`category` 即可；客户端点击「同步云端列表」或重启后自动生效。
- **更新灵动岛目录**：编辑 `island/plugins.json`，维护 `plugins` 条目并更新顶层 `version` 与 `updatedAt`。
