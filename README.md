# hushhh.

## 让其他窗口，退到背景里。

hushhh. 自动模糊后台窗口，让你专注眼前的工作。想看一眼参考图？鼠标移过去，停一下就能看。不用点击，移开就收起。

Keep your work in focus and blur the windows behind it. Hover to peek at a reference, then move away to dismiss it. No clicks needed.

**[下载 v0.3.1 · Download for macOS](https://github.com/asharpspoon/hushhh/releases/tag/v0.3.1)**　·　[反馈问题 · Report an issue](https://github.com/asharpspoon/hushhh/issues)

免费使用 / Free　·　macOS 14+　·　Apple Silicon & Intel　·　公开测试版 / Public beta

![排版时悬停查看银杏参考图，移开后继续设计封面。Hover to preview a reference without switching windows.](assets/hover.gif)

## 开始使用 · Getting started

1. 在 Releases 下载 DMG，打开后将应用拖入「应用程序」。
2. 从「应用程序」启动 hushhh.，跟随引导授权辅助功能，以便识别和切换窗口。默认置顶预览还需屏幕录制权限，也可选择「改用临时预览」。
3. 单击菜单栏图标切换模糊，右键或按住 Control 点按打开菜单。需要自动启动时，在设置中打开「登录时启动」。

1. Download the DMG from **Releases**, open it, and drag the app into **Applications**.
2. Launch hushhh. from **Applications**. Follow the Accessibility guide so the app can identify and switch between windows. For floating previews, grant Screen Recording access or choose **Use In-Place Preview** to skip it.
3. Click the menu bar icon to toggle blur. Right-click or Control-click to open the menu. To launch the app automatically, enable **Open at login** in **Settings**.

本版使用本地临时签名，尚未通过 Apple 公证。macOS 可能提示无法验证开发者。请先核对下载来源和发布页列出的 SHA-256。系统报告文件损坏或检测到恶意软件时请停止安装并反馈。

This build is ad hoc signed and has not been notarized by Apple. macOS may warn that it cannot verify the developer. Check the download source and compare the file’s SHA-256 checksum with the one on the release page. If macOS reports that the file is damaged or detects malware, stop the installation and report the issue.

### 从旧版升级 · Upgrading from an earlier version

已有 v0.2.1 至 v0.2.5 的用户可直接点「关于 → 检查更新」，下载完成后点「安装并重启」。macOS 可能要求重新授予辅助功能和屏幕录制权限。

On v0.2.1 through v0.2.5, choose **About → Check for Updates**, then **Install & Restart**. macOS may ask for Accessibility and Screen Recording access again.

v0.2.6 用户请手动安装一次。v0.3.0 起，应用会在启动时自动检查更新。

If you have v0.2.6, install this DMG manually once. Starting with v0.3.0, hushhh. checks for updates at launch.

## 日常使用 · Everyday use

设置、操作、关于三个页面均可单屏查看。应用名单每页显示 4 个应用，可用左右箭头翻页。右键点击语言按钮可恢复跟随系统语言。

Settings, Actions and About each fit on one screen. Use the arrows to browse app lists four at a time. Right-click the language button to follow the system language again.

| 想做的事 | 操作 |
| --- | --- |
| 临时看清后台窗口 | 将指针停在露出的窗口区域。可在「设置」中开启或关闭悬停预览。新用户默认选择「置顶」，未授权录屏时使用「临时」（Beta） |
| 对照两份文档 | 将清晰窗口数量设为 2，可为不同显示器分别配置 |
| 让某个应用始终清晰 | 在「操作」中添加到白名单 |
| 减少误点 | 将应用加入「始终模糊」并开启限制。关闭模糊会立即暂停「始终模糊」，重新开启模糊后沿用原设置 |
| 切换模糊或「始终模糊」 | 默认快捷键分别为 ⌥⌘H 和 ⌥⌘B，可自定义 |
| 更新应用 | v0.2.6 或早于 v0.2.1 的版本请手动安装最新 DMG。其他版本点「关于 → 检查更新」自动下载并验证新版，再点「安装并重启」 |

| Task | How to do it |
| --- | --- |
| Preview a background window | Hover over the visible part of the window. Toggle hover previews in Settings. New users start with **On top**. Without Screen Recording access, the app uses **In place** (Beta). |
| Compare two documents | Set the number of clear windows to 2. You can choose a different count for each display. |
| Keep an app clear | Add it to **Actions → Always clear**. |
| Prevent accidental clicks | Add the app to **Actions → Always Blur** and enable Always Blur. Turning blur off pauses Always Blur immediately. Turning blur back on restores your previous preference. |
| Toggle blur or Always Blur | Press ⌥⌘H for blur or ⌥⌘B for Always Blur. You can customize both shortcuts. |
| Update the app | On v0.2.6 or versions older than v0.2.1, install the latest DMG manually. Otherwise, choose **About → Check for updates** to download and verify an available update, then choose **Install & Restart**. |

## 权限与使用边界 · Permissions and limitations

置顶预览需要屏幕录制权限，用于显示目标窗口内容。授权可在系统设置中撤销。「始终模糊」用于减少误触，不能代替锁屏或敏感信息保护。共享屏幕前请自行检查可见内容。

The **On top** preview needs Screen Recording permission to show the selected window. You can revoke access in System Settings. Always Blur helps prevent accidental clicks. Lock your screen to protect sensitive information, and check what’s visible before sharing your screen.

反馈问题时，请注明应用版本号、macOS 版本、屏幕数量和复现步骤。Issues 公开可见，贴图前请遮住个人信息和业务内容。

When reporting a problem, include the app version, your macOS version, the number of displays, and steps to reproduce the issue. GitHub Issues are public. Hide personal and work information in screenshots before posting.

## 发布说明 · Distribution

此仓库用于产品介绍、安装包发布和问题反馈。hushhh. 免费使用，源代码保持私有。

This repository hosts the product guide, downloads, and issue tracker. The app is free to use. Its source code remains private.

早餐酒 · breakfastwine
