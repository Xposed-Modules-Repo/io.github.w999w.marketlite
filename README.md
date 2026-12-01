# 商店轻享 · MarketLite

小米应用商店界面自定义模块，支持广告和推荐展示调整、首页标签管理、底栏与个人页快捷入口。仅作用于小米应用商店，不修改安装验证、设备标识或安全检查。

**当前正式版：1.1.3（versionCode 17）**。可隐藏搜索推广词及底栏的短剧、游戏、小游戏；只保留首页和我的时，两个入口居中显示。已知规则针对 `com.xiaomi.market` 4.131.s.00（40008780）；小米 14 Pro 的澎湃 3、澎湃 4 环境均观察到这一构建，不代表支持所有商店版本。

## 实机截图

「短剧」「游戏」「小游戏」可以单独隐藏。只保留「首页」和「我的」时，两个按钮在底栏中央并排，保持原有大小。下图上方为调整前、下方为调整后。

![小米应用商店底部按钮居中效果](https://raw.githubusercontent.com/Xposed-Modules-Repo/io.github.w999w.marketlite/main/docs/screenshots/center-tabs.webp)

[查看隐藏三个入口的实机对照](https://raw.githubusercontent.com/Xposed-Modules-Repo/io.github.w999w.marketlite/main/docs/screenshots/hide-tabs.webp)

## 安装与使用

从[本仓库的 Releases](https://github.com/Xposed-Modules-Repo/io.github.w999w.marketlite/releases)下载正式版 APK，在 Vector 或兼容的 Xposed 框架中启用模块。建议作用域只选小米应用商店（`com.xiaomi.market`），然后强行停止并重新打开商店。停用模块后同样重启商店即可恢复其原始界面。

## 项目链接

- [源码与使用说明](https://github.com/w999w/MarketLite)
- [恢复说明](https://github.com/w999w/MarketLite/blob/main/docs/quick-app-recovery.md)
- 开源许可：GPL-3.0-or-later

非小米官方项目。
