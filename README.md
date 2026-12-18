# 薯条搜索 · Shutiao Search

一个轻量的桌面搜索入口：把搜索、常用站点、网页浏览和记录整理在一个界面里，启动快、体积小、不打扰。

官网：<https://franknan.dpdns.org>

---

## 这是什么

薯条搜索是一个**网页聚合入口 + 浏览器外壳**，不是搜索引擎本身。搜索由必应 / 谷歌提供，程序负责把入口、历史和下载整理到一起。

界面参考了「蔚蓝档案」的配色风格（自绘，不含任何官方素材），看起来比默认的系统窗口舒服一点。

## 下载

前往 **[Releases](https://github.com/WongErbei/shutiao-search/releases/latest)** 下载最新版本：

| 平台 | 文件 | 说明 |
|---|---|---|
| Windows | `Shutiao-Search-2.1.6-win-x64.exe` | Win10 / 11，64 位与 32 位通用 |
| Android | `Shutiao-Search-2.1.6-android.apk` | Android 7.0 (API 24) 及以上 |

也可以直接从官网下载页获取最新版本：<https://franknan.dpdns.org/download>

**Windows 版需要联网安装**：安装程序会检测 Microsoft Edge WebView2，缺了会自动从微软官方下载安装。

## 历史版本与回退

GitHub Releases 会**永久保留每一个已发布的版本**，即使最新版出现严重问题，也可以随时回退：

| 版本 | 实际发布时间（北京时间） | 说明 |
|---|---|---|
| [v2.1.6](https://github.com/WongErbei/shutiao-search/releases/tag/v2.1.6) | 2026-12-18 20:49 | 当前最新：硬件加速关闭确认 + 状态提示 |
| [v2.1.5](https://github.com/WongErbei/shutiao-search/releases/tag/v2.1.5) | 2026-12-18 20:23 | 更换企业邮箱、同步网站条款页 |
| [v2.1.4](https://github.com/WongErbei/shutiao-search/releases/tag/v2.1.4) | 2026-12-12 19:10 | 取消启动动画、修复白屏闪烁、日志轮转 |
| [v2.1.3](https://github.com/WongErbei/shutiao-search/releases/tag/v2.1.3) | 2026-11-29 11:10 | 修复自动更新安装 |
| [v2.1.2](https://github.com/WongErbei/shutiao-search/releases/tag/v2.1.2) | 2026-11-28 22:07 | 修复自动更新安装 |
| [v2.1.1](https://github.com/WongErbei/shutiao-search/releases/tag/v2.1.1) | 2026-11-28 21:57 | 首次启动协议改为逐份确认 |
| [v2.1.0](https://github.com/WongErbei/shutiao-search/releases/tag/v2.1.0) | 2026-11-28 21:28 | 补上开始菜单「卸载」入口 |
| [v2.0.9](https://github.com/WongErbei/shutiao-search/releases/tag/v2.0.9) | 2026-11-28 19:11 | 新增站内公告 |
| [v2.0.8](https://github.com/WongErbei/shutiao-search/releases/tag/v2.0.8) | 2026-11-28 18:22 | 自定义壁纸、酷狗账号登录 |
| [v2.0.7](https://github.com/WongErbei/shutiao-search/releases/tag/v2.0.7) | 2026-11-21 18:00 | Windows Installer 安装、SHA-256 校验 |
| [v2.0.6](https://github.com/WongErbei/shutiao-search/releases/tag/v2.0.6) | 2026-11-21 17:39 | 启动页固定为主站首页 |
| [v2.0.5](https://github.com/WongErbei/shutiao-search/releases/tag/v2.0.5) | 2026-11-15 15:52 | 设置面板补全浏览器选项 |
| [v2.0.4](https://github.com/WongErbei/shutiao-search/releases/tag/v2.0.4) | 2026-11-15 12:45 | 用户协议、免责声明、开源许可 |
| [v2.0.3](https://github.com/WongErbei/shutiao-search/releases/tag/v2.0.3) | 2026-11-15 12:01 | 新增隐私条款 |
| [v2.0.2](https://github.com/WongErbei/shutiao-search/releases/tag/v2.0.2) | 2026-11-14 15:24 | 加强网站与下载环节安全性 |

回退方法：在对应版本的 Release 页面下载 `Shutiao-Search-<版本>-win-x64.exe` 或 `-android.apk`，覆盖安装即可。
注意：旧版内置的自动更新仍会检测到官网的最新版本号并提示升级，回退后可以先忽略更新提示。

> 时间均为北京时间。v2.1.4 及之后取自 GitHub Release 的实际发布记录；更早版本取自本地安装包的最后构建时间。
> v2.0.2–v2.1.3 的安装包是 2026-12-18 补传归档的原版文件，未重新构建。
> 每个版本的 SHA-256 都写在对应的 Release 说明里，全量清单见 [SHA256SUMS-history.txt](https://github.com/WongErbei/shutiao-search/blob/main/SHA256SUMS-history.txt)。

## 功能

- **搜索聚合** —— 必应 / 谷歌一键切换
- **常用站点** —— 常用入口直接点，不用记网址
- **网页浏览** —— 内置 WebView2 内核，搜索结果在应用内打开
- **记录与下载** —— 浏览记录、下载记录本地保存，可随时清空
- **深色界面** —— 自绘顶栏与侧栏，跟随系统 DPI
- **隐私优先** —— 无账号、无注册、无广告、无统计 SDK 上报；数据都在本地
- **自动更新** —— 启动后检查官网版本号，有新版会提示

## 系统要求

**Windows**

- Windows 10 或更高（Win7 / 8 / 8.1 不支持，WebView2 在这些系统上装不上）
- 已安装 [Microsoft Edge WebView2](https://developer.microsoft.com/microsoft-edge/webview2/)（安装程序会自动处理）

**Android**

- Android 7.0（API 24）及以上
- 系统 WebView 版本 60+

## 版本

当前版本 **2.1.6**：

- 因更换企业邮箱，更新了条款里的联系方式（企业邮箱 shutiaosearch_official@shutiaosearch.top）
- 修复启动瞬间的白屏闪烁
- 修复改用 Windows Installer 安装后开始菜单缺少「卸载」入口的问题
- 修复自动更新装不上的问题
- 首次启动的协议改为逐份确认（隐私政策 / 用户协议 / 免责声明 / 开源许可 / Beta 用户协议）
- 完整更新日志见官网 <https://franknan.dpdns.org/tools/changelog>

## 说明与免责

- 本项目是**个人维护的免费工具**，按「现状」提供，不对可用性作担保。
- 搜索结果、外部链接内容由相应的第三方提供，与作者无关。
- 界面配色的灵感来自「蔚蓝档案」，相关名称与形象的权利归其权利人所有；本项目**不包含、不分发任何官方素材**，与其无隶属或授权关系。
- 如在 Windows 上遇到 SmartScreen「不常见的文件」提示，是因为安装包使用自签名证书，选择「仍要保留」即可。

## 反馈

- 官网右下角「提交反馈」
- 客服 QQ：3822909262
- 邮箱：shutiaosearch_official@shutiaosearch.top

## 版权

Copyright © 2026 Frank-楠, Inc.
