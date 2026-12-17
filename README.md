# App Error Tracker / 异常跟踪

[![GitHub license](https://img.shields.io/github/license/KitsunePie/AppErrorTracker?color=blue&style=flat-square)](https://github.com/KitsunePie/AppErrorTracker/blob/master/LICENSE)
[![GitHub CI](https://img.shields.io/github/actions/workflow/status/KitsunePie/AppErrorTracker/commit_ci.yml?label=CI%20builds&style=flat-square)](https://github.com/KitsunePie/AppErrorTracker/actions/workflows/commit_ci.yml)
[![GitHub release](https://img.shields.io/github/v/release/KitsunePie/AppErrorTracker?display_name=release&logo=github&color=green&style=flat-square)](https://github.com/KitsunePie/AppErrorTracker/releases)
![GitHub all releases](https://img.shields.io/github/downloads/KitsunePie/AppErrorTracker/total?label=downloads&style=flat-square)
![GitHub all releases](https://img.shields.io/github/downloads/Xposed-Modules-Repo/com.fankes.apperrorstracking/total?label=LSPosed%20downloads&labelColor=F48FB1&style=flat-square)

[![Telegram CI](https://img.shields.io/badge/CI%20builds-Telegram-blue.svg?logo=telegram&style=flat-square)](https://t.me/AppErrorTracker_CI)
[![Telegram Official Channel](https://img.shields.io/badge/official%20channel-Telegram-blue.svg?logo=telegram&style=flat-square)](https://t.me/AppErrorTracker)
[![Telegram Channel](https://img.shields.io/badge/channel-Telegram-blue.svg?logo=telegram&style=flat-square)](https://t.me/XiaofangDaily)
[![Telegram](https://img.shields.io/badge/discussion-Telegram-blue.svg?logo=telegram&style=flat-square)](https://t.me/XiaofangInternet)
[![QQ](https://img.shields.io/badge/discussion-QQ-blue.svg?logo=tencent-qq&logoColor=red&style=flat-square)](https://qm.qq.com/cgi-bin/qm/qr?k=dp2h5YhWiga9WWb_Oh7kSHmx01X8I8ii&jump_from=webapi&authKey=Za5CaFP0lk7+Zgsk2KpoBD7sSaYbeXbsDgFjiWelOeH4VSionpxFJ7V0qQBSqvFM)
[![QQ Channel](https://img.shields.io/badge/discussion-QQ%20频道-blue.svg?logo=tencent-qq&logoColor=red&style=flat-square)](https://pd.qq.com/s/44gcy28h)

<img src="https://github.com/KitsunePie/AppErrorTracker/blob/master/img-src/icon.png?raw=true" width = "100" height = "100" alt="LOGO"/>

简体中文用户请 [前往这里](#simplified-chinese) 以查看简体中文版自述文件内容。

---
## English

## Compatibility Notes

- **LSPosed** (scope: "System Framework") is recommended
- Minimum support Android 7.0

### Additional Cases

When an app intercepts errors through `Thread.UncaughtExceptionHandler` or tools such as **Bugly** without passing them to the system, the module
cannot capture them by default.

On Android 8.0+, you can enable "Record unreported errors" (off by default) to supplement these records through system logs:

- Supplemental records are only saved in Error History and do not trigger alerts. The app remains responsible for its crash UI
- If the same error later enters the system's crash handling process, the records are automatically merged and normal template-based alerts resume

Limitations: System logging mechanisms prevent this feature from covering every system. Errors caught by ordinary `try-catch` blocks in app code
are also outside its scope.

## Features List

- [x] Takes over the system's app crash dialogs
- [x] Provides multiple ways to report errors, including dialogs, notifications and Toasts
- [x] Displays errors from different app processes
- [x] Records error history, accessible from the "Error History" Quick Settings tile or the main screen
- [x] Groups similar errors by issue
- [x] App config templates let you set a separate error alert method for each app
- [x] Copies, shares and exports error reports

## Release Channels

| <img src="https://avatars.githubusercontent.com/in/15368?s=64&v=4" width = "30" height = "30" alt="LOGO"/> | [GitHub CI](https://github.com/KitsunePie/AppErrorTracker/actions/workflows/commit_ci.yml) | CI automatic builds (beta) |
|------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|----------------------------|

| <img src="https://github.com/peter-iakovlev/Telegram/blob/public/Icon.png?raw=true" width = "30" height = "30" alt="LOGO"/> | [Telegram CI Channel](https://t.me/AppErrorTracker_CI) | CI automatic builds (beta) |
|-----------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------|----------------------------|

| <img src="https://avatars.githubusercontent.com/in/15368?s=64&v=4" width = "30" height = "30" alt="LOGO"/> | [GitHub Releases](https://github.com/KitsunePie/AppErrorTracker/releases) | Official releases (stable) |
|------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------|----------------------------|

| <img src="https://avatars.githubusercontent.com/u/78217009?s=200&v=4?raw=true" width = "30" height = "30" alt="LOGO"/> | [Xposed-Modules-Repo](https://github.com/Xposed-Modules-Repo/com.fankes.apperrorstracking/releases) | Official releases (stable) |
|------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|----------------------------|

The release addresses of this module are limited to those listed above. We are not responsible for any impact caused by versions downloaded from other
unofficial channels.

### Choose a Module Version by Scenario

The installation packages of this project come in two tracks: **modern** and **legacy**.

- Versions marked **modern** are for Xposed frameworks that support the libxposed API, such as LSPosed
- Versions marked **legacy** are for Xposed frameworks that support the Xposed Framework API, such as old LSPosed (≤ 1.9.0), EdXposed, etc.

The **modern** version supports automatic hot reload on LSPosed 2.1.0+. After the first installation, later module updates take effect without
restarting system.

## Notes

1. This software is free and developed out of interest, for learning and communication only. If you obtained it from an unofficial channel by paying
   for it, you may have been defrauded, and you are welcome to report suspicious behavior to us.
2. This software is licensed under the **GNU Affero General Public License (AGPL 3.0)**. According to the license:
    1. Any derivative work must use the same AGPLv3 license
    2. The complete source code must be provided when distributing this software or its modified versions
    3. The original copyright notice and license information must be retained
    4. No additional restrictions may be imposed to limit others' free use of this software
3. We encourage free distribution and improvement under the terms of AGPLv3, but please respect the author's attribution and do not impersonate the
   original author

## More Projects

<!--suppress HtmlDeprecatedAttribute -->
<div align="center">
    <h2>Hey, wait a second! 👋</h2>
    <h3>If this project was helpful, why not stick around and check out more of my work below?</h3>
    <h3>Feel free to leave a follow or a star ⭐️ if they bring you value!</h3>
    <h1><a href="https://github.com/fankes/fankes/blob/main/project-promote/README.md">→ Click here to discover more of my projects ←</a></h1>
</div>

## Built with

This module is built with [YukiHook](https://github.com/HighCapable/YukiHook).

YukiHook is a modern hook API and Xposed module solution that makes developing Xposed modules easier and more reliable.

This module is powered by [KavaRef](https://github.com/HighCapable/KavaRef).

KavaRef is a modern Java reflection library implemented in Kotlin, designed to make your Xposed module development more stable and up-to-date.

Copyright © 2017 Fankes Studio(qzmmcn@163.com)

---
## Simplified Chinese

## 适配说明

- 推荐使用 **LSPosed** (作用域 “系统框架”)
- 最低支持 Android 7.0

### 额外情况的说明

当应用通过 `Thread.UncaughtExceptionHandler` 或 **Bugly** 等工具自行拦截异常、且未抛给系统时，模块默认无法捕获。

在 Android 8.0+ 系统上，你可以启用 “记录应用未上报的异常” (默认关闭)，通过系统日志来补全这部分记录：

- 补记内容仅写入异常历史，不会触发提醒，崩溃界面仍由原应用接管
- 若同一异常随后进入了系统崩溃流程，记录会自动合并，并恢复正常的模板提醒

局限性：受限于系统日志机制，无法覆盖所有系统。已被代码内普通 `try-catch` 捕获的异常也不在记录范围内。

## 功能列表

- [x] 接管系统的应用崩溃对话框
- [x] 提供对话框、通知栏、Toast 等多种异常提醒方式
- [x] 展示应用不同进程的异常
- [x] 记录异常历史，可通过通知栏磁贴 “异常历史” 进入和主界面进入
- [x] 按问题聚合同类型异常
- [x] 应用配置模板，为每个应用提供独立的异常提醒方式
- [x] 复制、分享、导出错误报告

## 发行渠道

| <img src="https://avatars.githubusercontent.com/in/15368?s=64&v=4" width = "30" height = "30" alt="LOGO"/> | [GitHub CI](https://github.com/KitsunePie/AppErrorTracker/actions/workflows/commit_ci.yml) | CI 自动构建 (测试版) |
|------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|----------------------|

| <img src="https://github.com/peter-iakovlev/Telegram/blob/public/Icon.png?raw=true" width = "30" height = "30" alt="LOGO"/> | [Telegram CI 频道](https://t.me/AppErrorTracker_CI) | CI 自动构建 (测试版) |
|-----------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------|----------------------|

| <img src="https://avatars.githubusercontent.com/in/15368?s=64&v=4" width = "30" height = "30" alt="LOGO"/> | [GitHub Releases](https://github.com/KitsunePie/AppErrorTracker/releases) | 正式版 (稳定版) |
|------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------|-----------------|

| <img src="https://avatars.githubusercontent.com/u/78217009?s=200&v=4?raw=true" width = "30" height = "30" alt="LOGO"/> | [Xposed-Modules-Repo](https://github.com/Xposed-Modules-Repo/com.fankes.apperrorstracking/releases) | 正式版 (稳定版) |
|------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------|-----------------|

| <img src="https://cdn.nlark.com/yuque/0/2023/png/39215739/1697095421529-avatar/0305d093-2687-4529-834f-505f11f1ac50.png" width = "30" height = "30" alt="LOGO"/> | [123 云盘](https://1857720810.share.123pan.cn/123pan/zdcUvd-XIh5d?pwd=aetr) | 正式版 (稳定版) |
|------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------|-----------------|

本模块发布地址仅限于上述所列出的地址，从其他非正规渠道下载到的版本或对您造成任何影响均与我们无关。

### 按场景选择模块版本

此项目的模块安装包采用双轨制，分为 **modern** 和 **legacy** 两个版本。

- 标有 **modern** 的版本适配支持 libxposed API 的 Xposed 框架，例如 LSPosed
- 标有 **legacy** 的版本适配支持 Xposed Framework API 的 Xposed 框架，例如旧版 LSPosed (≤ 1.9.0)、EdXposed 等

**modern** 版本的模块在 LSPosed 2.1.0+ 支持自动热重载功能，在首次安装后，接下来的版本中继续更新模块，不再需要重启系统即可生效。

## 注意事项

1. 本软件免费、由兴趣驱动开发，仅供学习交流使用。如果你是从其他非官方渠道付费获得本软件，可能已遭遇欺诈，欢迎向我们举报可疑行为。
2. 本软件采用 **GNU Affero General Public License (AGPL 3.0)** 许可证。根据该许可证的要求：
    1. 任何衍生作品必须采用相同的 AGPLv3 许可证
    2. 分发本软件或其修改版本时，必须提供完整的源代码
    3. 必须保留原始的版权声明及许可证信息
    4. 不得额外施加限制来限制他人对本软件的自由使用
3. 我们鼓励在遵守 AGPLv3 条款的前提下进行自由传播和改进，但请尊重作者署名权，勿冒用原作者名义

## 更多项目

<!--suppress HtmlDeprecatedAttribute -->
<div align="center">
    <h2>嘿，还请君留步！👋</h2>
    <h3>如果你觉得这个项目能给你提供帮助，不妨继续往下看看我的更多项目吧！</h3>
    <h3>如果这些项目能为你提供帮助，不妨为我点个关注或者 star ⭐️ 吧！</h3>
    <h1><a href="https://github.com/fankes/fankes/blob/main/project-promote/README-zh-CN.md">→ 查看更多关于我的项目，请点击这里 ←</a></h1>
</div>

## 基于以下项目构建

本模块使用 [YukiHook](https://github.com/HighCapable/YukiHook) 构建。

YukiHook 是一个现代化的 Hook API 与 Xposed 模块解决方案，让你的 Xposed 模块开发变得更轻松可靠。

本模块使用 [KavaRef](https://github.com/HighCapable/KavaRef) 强力驱动。

KavaRef 是一个使用 Kotlin 实现的现代化 Java 反射，让你的 Xposed 模块开发变得更稳定和现代化。

版权所有 © 2017 Fankes Studio(qzmmcn@163.com)
