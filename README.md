# 未央大冒险

Windows 64 位游戏下载与版本记录。这里提供游戏安装包、历史版本和文件校验信息。

**[下载最新正式版](https://github.com/zhshenry/VeangAdventure-Releases/releases/latest)**　·　[浏览历史版本](https://github.com/zhshenry/VeangAdventure-Releases/releases)

## 下载与安装

1. 打开正式版页面，在 Assets 中选择 `VeangAdventure-Setup-版本号-x64.exe`。GitHub 自动生成的 Source code 压缩包只包含发布仓库的说明文件。
2. 退出游戏，再运行安装程序。已有安装版请沿用原目录，升级会保留本地账号和存档文件。正在进行的对局不会跨重启保存。
3. 从开始菜单打开「未央大冒险」。同一房间的玩家请使用相同版本。

## 历史版本与更新

- 截至 v0.4.1 的历史程序仍使用原有更新服务。没有原仓库权限的玩家可在此直接下载并手动升级，无需登录 GitHub。请勿向他人提供账号或令牌。
- 从 v0.2.0 起提供 Windows 安装包。v0.1.x 为便携版，需手动迁移。请先备份旧版的 `UserData`，首次启动安装版前将其内容复制到 `%LOCALAPPDATA%\VeangAdventure\UserData`，已有数据时请勿直接覆盖。
- 带有 Pre-release 标记的版本保留作历史参考。发布页正文注明原始发布日期，GitHub 显示的页面发布时间可能为归档日期。

## 文件校验

安装前可在下载目录打开 PowerShell，运行以下命令，将输出与同名 `.sha256` 文件中的值核对。请将文件名替换为实际下载的版本。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\VeangAdventure-Setup-0.4.1-x64.exe
```

如校验值不符，请勿运行安装包。
