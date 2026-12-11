<p align="center">
  <img src="docs/assets/calendarplus-icon.png" width="96" height="96" alt="CalendarPlus 图标">
</p>

<h1 align="center">CalendarPlus</h1>

<p align="center">
  用 Rust 编写的原生 Windows 日历，离线优先，并提供 Minecraft 1.21.11
  Fabric 配套模组。
</p>

[English](README.md) · [Português (BR)](README.pt-BR.md) · [Português (PT)](README.pt-PT.md) · [Español (ES)](README.es-ES.md) · [Español (AR)](README.es-AR.md) · [简体中文](README.zh-CN.md)

CalendarPlus 将个人事件、任务和提醒保存在本地 SQLite 数据库中。无需账号，也
无需联网即可使用。Minecraft 模组通过本机回环连接在游戏中显示即将到来的
事件。

本项目不使用 Electron、JavaScript、TypeScript、Web 视图或遥测，也不提供
CalendarPlus 托管服务。

## 功能

### 桌面日历

- 八种视图：月、日、周、议程、即将到来、年、任务和统计。
- 事件与任务支持全天、时区、备注、地点、本地附件、颜色、分类和优先级。
- 重复事件（每天、每周、每月、每年），支持间隔、选择星期、按次数或日期结束。
- 每个条目可设置多个提醒，包括自定义分钟偏移。
- 搜索，按日历、分类、状态和优先级筛选，支持拖放重新安排时间。
- Windows 原生通知和应用内通知中心。
- 浅色、深色和跟随系统主题；六种强调色；三种界面密度。
- 六种界面语言，可即时切换；日期、时间、每周起始日和数字格式均按语言区域显示。
- JSON 备份与恢复、ICS 导入与导出、变更历史、数据库大小信息。
- 可选随 Windows 启动，以及离线模式。
- 所有数据保存在 `%APPDATA%\CalendarPlus`。

### Minecraft 集成（可选）

- 客户端 Fabric 模组，适用于 Minecraft 1.21.11，Java 21。
- HUD 显示即将到来的事件：位置、数量、缩放、全天事件和地点开关。
- 桌面提醒会以游戏内提醒卡片显示。
- 分页日历概览界面。
- 一次性配对码（`CAL-XXXX-XXXX`，有效期十分钟）。
- 仅在 `127.0.0.1:48765` 提供本地 HTTP/WebSocket API；设备令牌在桌面端以哈希形式存储。
- 自带设置界面；安装 Mod Menu 后与其集成。

参见 [Minecraft 集成](docs/minecraft.md) 和
[协议参考](docs/protocol.md)。

## 组件

| 组件 | 技术 | 产物 |
| --- | --- | --- |
| 桌面应用 | Rust、`eframe`/`egui`、SQLite | `calendarplus.exe` |
| 安装程序 | Rust、`eframe`/`egui` | `CalendarPlus-Setup.exe` |
| Minecraft 模组 | Java 21、Fabric | `calendarplus-1.0.0.jar` |

## 要求

**桌面端：** Windows 10 或 11，x86-64。安装程序不需要管理员权限。

**构建：** Rust 1.85+ 和 Git。构建模组需要 Java 21；项目已包含 Gradle
Wrapper。

**模组运行环境：** Minecraft 1.21.11、Fabric Loader 0.20.1+、Fabric API、
Java 21，可选 Mod Menu 17.0.1+。确切版本见
[Minecraft 集成](docs/minecraft.md)。


## 安装

维护者发布 GitHub Release 后，其中会包含安装程序、便携版可执行文件、模组 jar
和 `SHA256SUMS.txt`：
<https://github.com/hcn99/CalendarPlus/releases>。本源码树不表示已存在发布版本。

1. 运行 `CalendarPlus-Setup.exe`。
2. 选择是否创建桌面快捷方式，然后点击 **Install CalendarPlus**。
3. 从开始菜单启动 CalendarPlus。
4. 在本地添加事件。

安装程序将应用安装到 `%LOCALAPPDATA%\CalendarPlus`，并创建开始菜单快捷方式、
当前用户的卸载项，以及可选的桌面快捷方式。日历数据单独保存在
`%APPDATA%\CalendarPlus`，升级和卸载时都会保留，除非明确删除。

如需便携使用，可直接运行 `calendarplus.exe`。静默参数、卸载步骤、
SmartScreen 提示和故障排除见[安装说明](docs/installation.md)。

## 从源码构建

```powershell
# 桌面端
cd desktop
cargo build --release
New-Item -ItemType Directory -Force ..\dist | Out-Null
Copy-Item target\release\calendarplus.exe ..\dist\calendarplus.exe -Force

# 安装程序（嵌入 dist\calendarplus.exe）
cd ..\installer
cargo build --release
Copy-Item target\release\calendarplus-installer.exe ..\dist\CalendarPlus-Setup.exe -Force

# Minecraft 模组
cd ..\minecraft-mod
.\gradlew.bat build --no-daemon --console=plain
Copy-Item build\libs\calendarplus-1.0.0.jar ..\dist\ -Force
```

运行检查：

```powershell
cd desktop
cargo fmt --all -- --check
cargo clippy --all-targets -- -D warnings
cargo test
```

完整工作流见[开发指南](docs/development.md)，打包、校验和、标签和 GitHub 发布
命令见[发布指南](docs/releasing.md)。

## 快速开始

1. 创建日历，或使用内置的本地日历。
2. 点击 **新建事件** 添加事件或任务。
3. 设置提醒，并保持应用运行以接收 Windows 通知。
4. 打开 **设置 → 外观**，更改主题、强调色、密度、语言、每周起始日和时间格式。
5. 打开 **设置 → Minecraft** 配对模组。

## 语言

桌面界面提供以下语言：

| 语言区域 | 语言 |
| --- | --- |
| `en-US` | 英语（美国），默认 |
| `en-GB` | 英语（英国） |
| `en-AU` | 英语（澳大利亚） |
| `pt-BR` | 葡萄牙语（巴西） |
| `pt-PT` | 葡萄牙语（葡萄牙） |
| `zh-CN` | 简体中文 |

切换语言立即生效，无需重启。所有语言目录使用相同的消息键；缺失键或直接显示
原始标识符会导致测试失败。

文档提供英文、葡萄牙语（巴西和葡萄牙）、西班牙语（西班牙和阿根廷）和简体中文
版本。西班牙语仅用于文档；桌面界面目前不包含西班牙语目录。

## 数据与隐私

| 路径 | 内容 |
| --- | --- |
| `%APPDATA%\CalendarPlus\calendarplus.db` | 日历、事件、任务、设置、已配对设备的哈希和同步元数据 |
| `%APPDATA%\CalendarPlus\logs\calendarplus.log` | 循环诊断日志 |
| `%USERPROFILE%\Documents\CalendarPlus` | 备份和 ICS 导出的默认文件夹 |
| `%LOCALAPPDATA%\CalendarPlus` | 已安装的应用和卸载程序 |

- 不使用遥测、分析、崩溃上传或云账号。
- Minecraft 服务器仅绑定回环地址。
- 导出的备份和 ICS 文件包含私人日历数据，请谨慎保存和分享。
- 应用只读取你添加的本地附件路径，不会上传它们。

## 仓库结构

```text
desktop/          Rust 桌面应用、Fluent 语言目录、测试
installer/        Rust 当前用户安装程序和卸载程序
minecraft-mod/    Minecraft 1.21.11 的 Fabric 模组
docs/             安装、架构、协议、开发、发布文档
docs/assets/      项目图标
dist/             本地构建的发布产物（Git 忽略）
```

## 文档

- [安装说明](docs/installation.md)
- [架构](docs/architecture.md)
- [Minecraft 集成](docs/minecraft.md)
- [本地同步协议](docs/protocol.md)
- [开发指南](docs/development.md)
- [发布指南](docs/releasing.md)

## 贡献

欢迎提交错误报告、翻译和 pull request。开始之前请阅读
[CONTRIBUTING.md](CONTRIBUTING.md)。不要在 issue 或提交中包含 OAuth 凭据、
令牌、数据库或私人日历导出。

## 许可证

MIT。参见 [LICENSE](LICENSE)。Minecraft 是 Mojang Studios 的商标。
CalendarPlus 与 Mojang、Microsoft 或 Google 无关联。
