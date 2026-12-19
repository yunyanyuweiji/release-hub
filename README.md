# 程序发布中心

统一发布页：<https://yunyanyuweiji.github.io/release-hub/>

这里集中存放我维护的程序的发布信息和下载入口。更新清单是 `docs/apps.json`，发布页是 `docs/index.html`，由 GitHub Pages 托管。

## 程序列表

| 程序 | 类型 | 状态 |
| --- | --- | --- |
| Excel核价助手 | Windows 应用 | 已接入 |
| 店铺提成助手 | Chrome 扩展 | 待接入 |
| Spec Edit Helper | 油猴脚本 | 待接入 |
| Project Zomboid Mods | 游戏 Mod | 待接入 |

最新版本、发布时间和下载地址以[发布页](https://yunyanyuweiji.github.io/release-hub/)为准。

## 下载与安装

- **Windows 安装包**：下载 `ExcelCleaner-v<版本>-Setup.exe`，双击后按提示安装。安装到当前用户目录，不需要管理员权限。
- **便携版**：下载 `ExcelCleaner-v<版本>-Portable.zip` 并解压后直接运行。
- **校验**：发布页和 `apps.json` 均提供 SHA256 与文件大小，可在 PowerShell 中执行 `Get-FileHash -Algorithm SHA256 <文件名>` 核对。

## 目录结构

```text
release-hub/
├─ docs/
│  ├─ index.html          # 统一发布页（GitHub Pages 根目录）
│  └─ apps.json           # 所有程序的最新版本清单
├─ userscripts/           # 油猴脚本（后续）
├─ extensions/            # 自托管扩展更新清单（后续）
└─ README.md
```

## 发布约定

- 一个程序的版本对应一个 GitHub Release，tag 为 `<app-id>-v<版本>`，例如 `excel-cleaner-v2.5.1`。
- 先上传 Release 资产，再更新 `docs/apps.json`，确保清单里的下载地址已经可用。
- 清单格式为 `schema: 1`，字段说明见 `docs/apps.json` 中的现有条目。
- 发布资产和清单都只使用 HTTPS 链接，并在清单中提供 SHA256 和文件大小。
- 回滚时保留旧 Release 资产，把 `docs/apps.json` 对应条目改回上一个版本即可。

## 本地预览

```powershell
python -m http.server 8000 --directory docs
```

然后打开 <http://127.0.0.1:8000/>。
