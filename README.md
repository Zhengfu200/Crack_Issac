# Crack_Issac

The Binding of Isaac: Rebirth 的 Goldberg Emulator（gbe_fork）配置，用于在无 Steam 环境下运行游戏并支持局域网联机，本仓库仅提供补丁用于学习交流使用，正版游戏文件请自行获取！

## 项目结构

```
Issac/
├── isaac-ng.exe                  # 游戏主程序
├── steam_api.dll                 # Goldberg Emulator 替换的 Steam API 库
└── steam_settings/
    ├── configs.main.ini          # 模拟器主配置（网络/联机/统计）
    ├── configs.user.ini          # 用户配置（昵称/Steam ID/存档路径）
    └── steam_appid.txt           # Steam App ID（250900）
```

## 配置说明

### configs.user.ini — 用户配置

| 配置项 | 值 | 说明 |
|--------|-----|------|
| `account_name` | `IsaacPlayer` | 联机时显示的昵称，可自行修改 |
| `account_steamid` | `76561199525626616` | Steam64 ID，联机时必须修改为不同的ID，否则无法搜到房间 |
| `language` | `schinese` | 游戏语言（简体中文） |
| `ip_country` | `CN` | IP 所在国家 |
| `local_save_path` | `./savegames` | 存档保存在游戏目录下savegames文件夹内，而非 `%APPDATA%` |

## 使用方法

1. 将所有文件放入以撒游戏根目录，确保 `isaac-ng.exe` 与 `steam_api.dll` 在同一目录下。
2. 直接运行 `isaac-ng.exe` 启动游戏，无需 Steam。

## 局域网联机

1. 确保所有玩家使用相同的 Goldberg Emulator 配置，特别是 `listen_port`（默认 `47584`）。
2. 各玩家在 `steam_settings/configs.user.ini` 中设置不同的 `account_steamid` 以区分身份，设置不同的`account_name`以设置游戏内名字。
3. 确保防火墙放行 UDP/TCP `47584` 端口。
4. 主机在游戏内创建联机房间，其他玩家通过局域网加入，可通过蓝盾（Radmin VPN）联机。

## 存档位置

存档以便携方式保存在 `savegames/250900/` 目录下，与游戏程序同级。
