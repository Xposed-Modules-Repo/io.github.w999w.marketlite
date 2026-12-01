# 商店轻享 · MarketLite

小米应用商店界面自定义模块，支持广告和推荐展示调整、首页标签管理、底栏与个人页快捷入口。仅作用于小米应用商店，不修改安装验证、设备标识或安全检查。

**1.2.0 界面预览**：浅色玻璃设置页、按可见按钮数量收缩的商店底部胶囊。已知规则针对 `com.xiaomi.market` 4.131.s.00（40008780）；小米 14 Pro 的澎湃 3、澎湃 4 环境均观察到这一构建，不代表支持所有商店版本。

## 实机截图

下图为 1.2.0 界面预览，在小米 14 Pro（澎湃 4）实机截取，已裁掉系统状态栏。

<p><img src="https://raw.githubusercontent.com/Xposed-Modules-Repo/io.github.w999w.marketlite/main/docs/screenshots/home.webp" width="32%" alt="模块首页：商店适配状态与 Vector 连接"> <img src="https://raw.githubusercontent.com/Xposed-Modules-Repo/io.github.w999w.marketlite/main/docs/screenshots/settings.webp" width="32%" alt="模块配置：去广告、界面、工具三个分区"></p>

**商店底栏**：仅保留「首页」和「我的」时，按钮与外层圆角背景一同居中收缩。

![实机商店底部自适应胶囊](https://raw.githubusercontent.com/Xposed-Modules-Repo/io.github.w999w.marketlite/main/docs/screenshots/bottom-bar.webp)

[此前的入口隐藏对照](https://raw.githubusercontent.com/Xposed-Modules-Repo/io.github.w999w.marketlite/main/docs/screenshots/hide-tabs.webp) · [此前的按钮居中对照](https://raw.githubusercontent.com/Xposed-Modules-Repo/io.github.w999w.marketlite/main/docs/screenshots/center-tabs.webp)

## 安装与使用

从[本仓库的 Releases](https://github.com/Xposed-Modules-Repo/io.github.w999w.marketlite/releases)下载正式版 APK，在 Vector 或兼容的 Xposed 框架中启用模块。建议作用域只选小米应用商店（`com.xiaomi.market`），然后强行停止并重新打开商店。停用模块后同样重启商店即可恢复其原始界面。

## 项目链接

- [源码与使用说明](https://github.com/w999w/MarketLite)
- [恢复说明](https://github.com/w999w/MarketLite/blob/main/docs/quick-app-recovery.md)
- 开源许可：GPL-3.0-or-later

非小米官方项目。
