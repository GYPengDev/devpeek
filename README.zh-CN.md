<h1 align="center">DevPeek</h1>

<p align="center">
  <strong>本地 HTTP(S) 抓包 — MITM 代理、参数转换、可视化 Mock、WebSocket、Android 扫码接入</strong>
</p>

<p align="center">
  <a href="https://devpeek.ypgao.com/">官网</a> ·
  <a href="https://devpeek.ypgao.com/docs/">使用文档</a> ·
  <a href="https://devpeek.ypgao.com/changelog/">更新日志</a> ·
  <a href="https://devpeek.ypgao.com/pricing/">定价</a> ·
  <a href="https://github.com/GYPengDev/devpeek/releases">Releases</a>
</p>

<p align="center">
  <a href="https://devpeek.ypgao.com/"><img src="https://img.shields.io/badge/下载-Windows-blue?style=for-the-badge" alt="下载 DevPeek Windows 版"></a>
  <a href="https://devpeek.ypgao.com/"><img src="https://img.shields.io/badge/下载-macOS-black?style=for-the-badge" alt="下载 DevPeek macOS 版"></a>
  <a href="https://devpeek.ypgao.com/docs/quick-start/"><img src="https://img.shields.io/badge/教程-快速开始-green?style=for-the-badge" alt="DevPeek 快速开始"></a>
</p>

<p align="center">
  <a href="./README.md">English README</a>
</p>

<p align="center">
  <img src="https://devpeek.ypgao.com/devpeek.png" alt="DevPeek 标志" width="96" height="96">
</p>

---

DevPeek 是面向开发与测试的 **Windows / macOS** 本机 **HTTP(S) 抓包**工具：MITM 代理、SSL 包含 / 排除、参数转换、可视化 Mock、WebSocket / WS Flow。**1.4.0 Beta** 另提供 Android 扫码接入与互传。

核心理念：

> **抓包 + 参数转换 + 可视化 Mock**

界面原则：

> **左边放工作，中间放对象，右边放临时工具，完整功能交给菜单。**

> **关于本仓库：** DevPeek 的 **官方发布、文档索引与反馈入口**。应用**源码闭源**，不在此公开。

---

## 和 Charles / Fiddler 差在哪？

传统抓包工具擅长 TLS 解密和接口分析。DevPeek 补的是「解密之后」的联调链路：

| 场景 | 常见痛点 | DevPeek 做法 |
|------|----------|--------------|
| HTTPS 已解密，字段仍是 AES/Base64 | 在代理、脚本、Postman 之间来回复制密文 | [**参数转换**](./docs/param-transform.md) — 界面里改明文，发出时自动加密 |
| Mock 规则手写成本高 | 每个接口写正则、改 JSON | 从已抓请求上**可视化**配 Mock；**分组**按场景启停 |
| 安卓测试机要接代理 | 每次手填 Wi‑Fi 代理，交接设备容易忘改 | [**Android 配套 App**](./docs/android-app.md) — 扫码走系统 VPN，连上后可互传文件 |
| 同事要对同一条请求 | 导文件、对时间戳 | 局域网协作 — 把明文 HTTP 发给伙伴 |
| 长连接 WS / WSS | HTTP 工具只看到握手 | WebSocket 会话 + [WS Flow](./docs/websocket.md) 虚拟服务端 |

延伸阅读：[Charles 替代 — 什么时候选 DevPeek](./docs/charles-alternative.md)

---

## 界面怎么摆

主窗口不是一条越来越长的功能 Sidebar。

- **顶栏**：客户端 Tab，以及 **抓包 / 调试** 两种工作模式；菜单是「代理 / 视图 / 设置 / 关于」。
- **左边**：请求列表（工作区），不是功能导航。
- **中间**：当前请求详情（头、体、参数转换明文、Mock 命中）。
- **右边**：窄工具条。点开才展开临时面板：手机、协作、Mock、WS Flow、转发、历史记录；用完关掉。
- **底部**：调试 API 是抽屉，从当前请求改参再发，不是常驻的 Postman。

低频配置（SSL、CA、弱网、Breakpoint、MCP）放在菜单里，不和请求列表抢注意力。

---

## 界面预览

<p align="center">
  <img src="https://devpeek.ypgao.com/docs/figures/proxy_requestlist.png" alt="DevPeek 抓包列表与按客户端分 Tab" width="720">
  <br><em>抓包 — 按设备分 Tab，HTTPS 解密后查看 Body</em>
</p>

<p align="center">
  <img src="https://devpeek.ypgao.com/docs/figures/android_pairing_desktop.png" alt="DevPeek 桌面端手机面板中的配对二维码" width="720">
  <br><em>Android — 右侧「手机」面板出示配对码，扫码接入代理</em>
</p>

<p align="center">
  <img src="https://devpeek.ypgao.com/docs/figures/param_transform_rule_wizard.png" alt="DevPeek 参数转换规则向导" width="720">
  <br><em>参数转换 — 加密字段规则向导</em>
</p>

<p align="center">
  <img src="https://devpeek.ypgao.com/docs/figures/mock_wizard_features.png" alt="DevPeek 可视化 Mock 配置" width="720">
  <br><em>可视化 Mock — 从请求上拾取特征</em>
</p>

---

## 主要能力

**抓包与检查**

- 本机 HTTP(S) MITM 代理（自签 CA；SSL **包含 / 排除**名单，排除优先走隧道）
- 按客户端 IP 分 Tab（手机、浏览器、测试 App 互不干扰）
- 响应体搜索（正则、大小写）；协议 / 方法筛选；树形按 Host 分组
- 断点、弱网、生命周期脚本
- 请求置顶、列宽会记住；清空时可保留置顶

**参数转换**（差异化能力）

- Base64、AES、自定义脚本等规则
- 详情、Mock 篡改弹窗、调试 API 默认与**明文**交互，发送时自动加密
- [GitHub 短文](./docs/param-transform.md) · [官网完整教程](https://devpeek.ypgao.com/docs/param-transform/)

**Mock 与转发**

- 仅拦请求或仅拦响应；规则**分组**，组内批量启停；手动 Mock 用全屏篡改弹窗
- Map Route / 转发规则（整域或 `host + path` 前缀）对接本地服务；入口在右侧「转发」面板或「代理」菜单

**WebSocket**

- 经代理的 **WS / WSS** 会话与 HTTP 并列（握手、帧、模拟发送、文本帧拦截、HAR 导出）
- WS Flow：单文件规则充当虚拟服务端 — [GitHub 短文](./docs/websocket.md) · [官网教程](https://devpeek.ypgao.com/docs/wsmock-dsl/)

**Android 配套 App**（1.4.0 Beta）

- 扫码 / 粘贴链接 / 手填地址，经系统 VPN 接入当前 DevPeek，不必改 Wi‑Fi 代理
- App 内辅助安装该台电脑的 CA；桌面「手机」面板可互传文字、图片、文件
- [GitHub 短文](./docs/android-app.md) · [官网教程](https://devpeek.ypgao.com/docs/android-app/)

**其他**

- 局域网协作 · Chromium 扩展导入 · SQLite 历史 · Windows / macOS 自动更新 · MCP（菜单内开启）

桌面端**基础功能永久免费**，Pro / 团队版见 [定价](https://devpeek.ypgao.com/pricing/)。

---

## 5 分钟上手

1. 在 [官网](https://devpeek.ypgao.com/) 或 [GitHub Releases](https://github.com/GYPengDev/devpeek/releases) 下载 Windows 或 macOS 安装包。
2. 把流量送进代理：本机可开系统代理；**Android** 打开右侧「手机」面板扫码；**iOS** 仍在 Wi‑Fi 里填 `电脑局域网IP:端口`（标题栏可一键复制）。
3. 在该设备安装并**完全信任**根 CA；目标域名加入 SSL **包含**名单。个别站点证书异常可放进**排除**名单走隧道。
4. 顶栏停在 **抓包**：左侧选请求，中间看详情。改参重发用底部 **调试 API**。要镜像手机 HTML 页面，顶栏切到 **调试**。

清单与排错：[docs/quick-start.md](./docs/quick-start.md) · [官网快速开始](https://devpeek.ypgao.com/docs/quick-start/)

---

## 下载

| 渠道 | 链接 |
|------|------|
| **官网（推荐）** | https://devpeek.ypgao.com/ |
| **GitHub Releases** | https://github.com/GYPengDev/devpeek/releases |
| 安装与证书 | https://devpeek.ypgao.com/docs/install/ |

当前发布 **Windows**（NSIS）与 **macOS**（DMG，Apple Silicon / Intel）安装包。安装包在官网；本仓库跟踪说明与链接。

---

## GitHub 文档 vs 官网

本仓库放 **场景向短文**，方便搜索与发现；带视频、分步截图的完整手册在官网。

| 主题 | GitHub（摘要） | 官网（完整） |
|------|----------------|--------------|
| 快速开始 | [docs/quick-start.md](./docs/quick-start.md) | [中文](https://devpeek.ypgao.com/docs/quick-start/) · [EN](https://devpeek.ypgao.com/en/docs/quick-start/) |
| Charles 替代 | [docs/charles-alternative.md](./docs/charles-alternative.md) | [抓包文档](https://devpeek.ypgao.com/docs/capture/) |
| 参数转换 | [docs/param-transform.md](./docs/param-transform.md) | [中文](https://devpeek.ypgao.com/docs/param-transform/) · [EN](https://devpeek.ypgao.com/en/docs/param-transform/) |
| Android 配套 App | [docs/android-app.md](./docs/android-app.md) | [中文](https://devpeek.ypgao.com/docs/android-app/) · [EN](https://devpeek.ypgao.com/en/docs/android-app/) |
| WebSocket / WS Flow | [docs/websocket.md](./docs/websocket.md) | [中文](https://devpeek.ypgao.com/docs/websocket/) · [EN](https://devpeek.ypgao.com/en/docs/websocket/) |
| 移动端网页调试 | [docs/mobile-h5-debugging.md](./docs/mobile-h5-debugging.md) | [中文](https://devpeek.ypgao.com/docs/debug-replay/) · [EN](https://devpeek.ypgao.com/en/docs/debug-replay/) |

---

## 更新日志

近期版本摘要：[CHANGELOG.md](./CHANGELOG.md)

完整逐版说明：[devpeek.ypgao.com/changelog](https://devpeek.ypgao.com/changelog/)

---

## 反馈

- **缺陷：** [提交 Issue](https://github.com/GYPengDev/devpeek/issues/new?template=bug_report.yml)
- **功能建议：** [Feature request](https://github.com/GYPengDev/devpeek/issues/new?template=feature_request.yml)
- **使用问题：** [Discussions](https://github.com/GYPengDev/devpeek/discussions) · [联系我们](https://devpeek.ypgao.com/contact/)
- **安全：** [SECURITY.md](./SECURITY.md)

---

## 相关仓库

| 仓库 | 说明 |
|------|------|
| [devpeek-site](https://github.com/GYPengDev/devpeek-site) | 官网源码（Nuxt） |
| [examples/](./examples/) | 配置示例索引 |

---

## 适用人群

移动端前端 · Hybrid / uni-app · RN / Flutter WebView · 壳内 H5 · 需要在真机联调的测试工程师。

---

## 许可

DevPeek 为**专有软件**，保留所有权利。

本仓库仅含文档、发布信息与社区模板，不含应用源码。
