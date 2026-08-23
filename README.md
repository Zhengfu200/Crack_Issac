# The Binding of Isaac — Steam 模拟器配置

本项目是基于 [Goldberg Emulator](https://gitlab.com/Mr_Goldberg/goldberg_emulator) 的《以撒的结合》(The Binding of Isaac) 本地配置目录。通过替换官方 `steam_api.dll`，可在未登录 / 未安装 Steam 客户端的环境下运行游戏并保留存档、成就等 Steam 功能。

> 本目录仅包含配置文件与模拟器 DLL，**不包含游戏本体**。请将本目录中的文件放到游戏可执行文件所在目录使用。

---

## 目录结构

```
Issac/
├── steam_api.dll                         Goldberg 模拟器动态链接库
├── README.md                             本说明文档
└── steam_settings/                       模拟器配置文件夹
    ├── configs.user.ini                  用户配置（账号、语言、端口、存档路径）
    ├── steam_appid.txt                   游戏 Steam AppID
    ├── DLC.txt                           DLC 列表（AppID = 名称）
    └── steam_interfaces.txt              Steam 接口版本声明
```

---

## 配置文件说明

### `steam_settings/steam_appid.txt`

记录游戏的 Steam AppID，模拟器据此识别游戏身份。

```
250900
```

> `250900` 即《The Binding of Isaac: Rebirth》主程序 AppID。

### `steam_settings/configs.user.ini`

用户级配置文件，分三个节：

| 节                  | 字段             | 说明                                           | 默认值              |
|---------------------|------------------|------------------------------------------------|---------------------|
| `[user::general]`   | `account_name`   | 模拟的 Steam 昵称                              | `zhengfu200`        |
|                     | `account_steamid`| 模拟的 64 位 SteamID（17 位数字）              | `76561199561698781` |
|                     | `language`       | 游戏语言                                       | `schinese`          |
| `[main::connectivity]` | `listen_port` | 本地监听端口（用于 LAN / 本地联机）            | `47584`            |
| `[user::saves]`     | `local_save_path`| 本地存档目录（相对路径）                       | `savegames`         |

完整示例：

```ini
[user::general]
account_name=zhengfu200
account_steamid=76561199561698781
language=schinese

[main::connectivity]
listen_port=47584

[user::saves]
local_save_path=savegames
```

### `steam_settings/DLC.txt`

声明游戏所拥有的 DLC，每行格式为 `AppID = 名称`。模拟器会将这些 DLC 视为已拥有：

```
1426300 = The Binding of Isaac: Repentance
401920  = The Binding of Isaac: Afterbirth
570660  = The Binding of Isaac: Afterbirth+
322660  = The Binding of Isaac: Rebirth - Soundtrack
3353470 = The Binding of Isaac: Repentance+
```

### `steam_settings/steam_interfaces.txt`

声明模拟器需要伪装的 Steam SDK 接口版本号，供 `steam_api.dll` 在游戏请求对应接口时返回正确的版本字符串。共 21 个接口，例如：

```
SteamClient017
SteamUser023
SteamFriends017
...
```

> 通常无需手动修改；当游戏因接口版本不匹配报错时，可对照官方 SDK 版本调整。

---

## 使用方法

1. **备份游戏原文件**：进入游戏安装目录，将官方 `steam_api.dll` 重命名为 `steam_api.dll.bak` 以便恢复。
2. **复制本项目文件**：将本目录下的 `steam_api.dll` 与 `steam_settings/` 文件夹一起复制到游戏可执行文件（如 `isaac-ng.exe`）所在目录。
3. **修改个人配置**：编辑 `steam_settings/configs.user.ini`，将 `account_name` 与 `account_steamid` 改为你自己的信息。
   - SteamID 可在 [steamid.io](https://steamid.io/) 查询，取 64 位形式（以 `7656` 开头）。
4. **启动游戏**：直接运行游戏即可，存档将保存在 `local_save_path` 指定的 `savegames` 目录下。

---

## 免责声明

本项目仅用于学习与个人存档备份目的。Goldberg Emulator 为开源项目，本项目不分发其源代码，仅包含针对《以撒的结合》的配置文件。请通过合法渠道购买并运行游戏，遵守当地法律法规。
