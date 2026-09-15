<h1 align="center">DevPeek</h1>

<p align="center">
  <strong>Local HTTP(S) packet capture — MITM proxy, param transform, visual Mock, WebSocket, Android scan-to-connect</strong>
</p>

<p align="center">
  <a href="https://devpeek.ypgao.com/">Website</a> ·
  <a href="https://devpeek.ypgao.com/en/docs/">Documentation</a> ·
  <a href="https://devpeek.ypgao.com/en/changelog/">Changelog</a> ·
  <a href="https://devpeek.ypgao.com/en/pricing/">Pricing</a> ·
  <a href="https://github.com/GYPengDev/devpeek/releases">Releases</a>
</p>

<p align="center">
  <a href="https://devpeek.ypgao.com/"><img src="https://img.shields.io/badge/Download-Windows-blue?style=for-the-badge" alt="Download DevPeek for Windows"></a>
  <a href="https://devpeek.ypgao.com/"><img src="https://img.shields.io/badge/Download-macOS-black?style=for-the-badge" alt="Download DevPeek for macOS"></a>
  <a href="https://devpeek.ypgao.com/en/docs/quick-start/"><img src="https://img.shields.io/badge/Docs-Quick%20Start-green?style=for-the-badge" alt="DevPeek quick start"></a>
</p>

<p align="center">
  <a href="./README.zh-CN.md">中文说明</a>
</p>

<p align="center">
  <img src="https://devpeek.ypgao.com/devpeek.png" alt="DevPeek logo" width="96" height="96">
</p>

---

DevPeek is a **Windows / macOS** local **HTTP(S) capture** app: MITM proxy, SSL include/exclude, param transform, visual Mock, and WebSocket / WS Flow. **1.4.0 Beta** adds Android scan-to-connect and file transfer.

It is built around:

> **Capture + param transform + visual Mock**

And this workspace rule:

> **Work on the left, the object in the middle, temporary tools on the right, full capabilities in the menus.**

> **About this repository:** Official **distribution, docs index, and feedback hub**. Application source code is **proprietary** and not published here.

---

## Why not stop at Charles or Fiddler?

Classic proxy tools excel at TLS interception and API inspection. DevPeek targets the gap after that:

| Scenario | Typical pain | DevPeek angle |
|----------|--------------|---------------|
| Body is HTTPS-plain but fields are AES/Base64 | Copy ciphertext between proxy, scripts, and Postman | [**Param transform**](./docs/param-transform.md) — edit plaintext in-app, re-encrypt on send |
| Mock rules are tedious to hand-write | Regex and JSON editing for every endpoint | Visual Mock from a captured request; **groups** to switch scenes |
| Android test devices need a proxy | Re-enter Wi‑Fi proxy every time a device is handed over | [**Android companion**](./docs/android-app.md) — scan a QR, system VPN, then transfer files |
| Teammate needs the same request | Export files, sync timestamps manually | LAN collaboration — send a plaintext HTTP request to a peer |
| Long-lived WS / WSS | HTTP tools hide handshake and frames | WebSocket sessions + [WS Flow](./docs/websocket.md) as a virtual server |

See also: [Charles Proxy alternative — when to pick DevPeek](./docs/charles-alternative.md)

---

## How the window is laid out

The main window is not a growing feature sidebar.

- **Title bar:** client tabs and **Capture / Debug** work modes. Menus are **Proxy / View / Settings / About**.
- **Left:** the request list (the workspace), not a feature catalog.
- **Center:** the current request (headers, bodies, param-transform plaintext, Mock hits).
- **Right:** a thin rail. Click to open a closable panel: Phone, Collaboration, Mock, WS Flow, Forward, History.
- **Bottom:** Debug API is a drawer. Edit the current request and send again — not a permanent Postman.

Low-frequency setup (SSL, CA, throttling, Breakpoint, MCP) stays in menus so it does not compete with the request list.

---

## Screenshots

<p align="center">
  <img src="https://devpeek.ypgao.com/docs/figures/proxy_requestlist.png" alt="DevPeek HTTPS capture list with per-client tabs" width="720">
  <br><em>Capture — per-device tabs, decrypted HTTPS bodies</em>
</p>

<p align="center">
  <img src="https://devpeek.ypgao.com/docs/figures/android_pairing_desktop.png" alt="Pairing QR code in the DevPeek desktop Phone panel" width="720">
  <br><em>Android — scan the QR in the right-side Phone panel</em>
</p>

<p align="center">
  <img src="https://devpeek.ypgao.com/docs/figures/param_transform_rule_wizard.png" alt="DevPeek param transform rule wizard for encrypted API fields" width="720">
  <br><em>Param transform — rule wizard for encrypted request fields</em>
</p>

<p align="center">
  <img src="https://devpeek.ypgao.com/docs/figures/mock_wizard_features.png" alt="DevPeek visual Mock rule builder" width="720">
  <br><em>Visual Mock — pick traits from a live request</em>
</p>

---

## Core capabilities

**Capture & inspection**

- Local HTTP(S) MITM proxy (generated CA; SSL **include / exclude** lists — exclude wins and stays a tunnel)
- Client tabs by IP — phone, browser, test app stay separated
- Response-body search (regex, case options); protocol / method filters; tree view by Host
- Breakpoints, throttling, lifecycle scripts
- Pin requests; remembered column widths; optional keep-pinned-on-clear

**Param transform** *(differentiator)*

- Rules for Base64, AES, custom scripts
- Details, Mock tamper dialog, and Debug API default to **plaintext**; outbound requests re-encrypt automatically
- [GitHub guide](./docs/param-transform.md) · [Full docs on website](https://devpeek.ypgao.com/en/docs/param-transform/)

**Mock & routing**

- Request-only or response-only intercept; **rule groups** with batch on/off; manual Mock uses a full-screen tamper dialog
- Map Route / forward rules (`host` or `host + path` prefix) for local backends; open from the right **Forward** panel or the Proxy menu

**WebSocket**

- Proxied **WS / WSS** sessions alongside HTTP (handshake, frames, simulate send, text-frame intercept, HAR export)
- WS Flow: a single-file virtual server — [GitHub guide](./docs/websocket.md) · [Website](https://devpeek.ypgao.com/en/docs/wsmock-dsl/)

**Android companion** *(1.4.0 Beta)*

- Scan / paste a link / type an address; a system VPN sends HTTP(S) to this DevPeek without editing Wi‑Fi proxy
- In-app help to install this computer’s CA; the desktop Phone panel transfers text, images, and files
- [GitHub guide](./docs/android-app.md) · [Website](https://devpeek.ypgao.com/en/docs/android-app/)

**Also included**

- LAN collaboration · Chromium extension import · SQLite history · Windows / macOS auto-update · MCP (enabled from the menu)

Core desktop features are **free forever**. Pro & Team tiers: [pricing](https://devpeek.ypgao.com/en/pricing/).

---

## Quick start (5 minutes)

1. [Download](https://devpeek.ypgao.com/) the Windows or macOS installer (or [GitHub Releases](https://github.com/GYPengDev/devpeek/releases)).
2. Send traffic into the proxy: enable system proxy on this PC; on **Android** open the right-side **Phone** panel and scan; on **iOS** still set Wi‑Fi proxy to `PC_LAN_IP:port` (copy from the title bar).
3. Install & fully trust the DevPeek root CA on that device; add target hosts to the SSL **include** list. Put broken-certificate hosts on the **exclude** list so they stay tunnels.
4. Stay on **Capture**: pick a row on the left, inspect it in the center. Resend from the bottom **Debug API** drawer. To mirror a phone HTML page, switch the title bar to **Debug**.

Checklist & troubleshooting: [docs/quick-start.md](./docs/quick-start.md) · [Website quick start](https://devpeek.ypgao.com/en/docs/quick-start/)

---

## Download

| Channel | URL |
|---------|-----|
| **Official (recommended)** | https://devpeek.ypgao.com/ |
| **GitHub Releases** | https://github.com/GYPengDev/devpeek/releases |
| Install & certificates | https://devpeek.ypgao.com/en/docs/install/ |

**Windows** (NSIS) and **macOS** (DMG, Apple Silicon and Intel) are published on the website. Installers stay on the official site; this repo tracks notes and links.

---

## Docs on GitHub vs website

This repo hosts **short, scenario-focused guides** for discovery and search. Step-by-step manuals with videos and figures live on the website.

| Topic | GitHub (summary) | Website (full manual) |
|-------|------------------|------------------------|
| Quick start | [docs/quick-start.md](./docs/quick-start.md) | [EN](https://devpeek.ypgao.com/en/docs/quick-start/) · [ZH](https://devpeek.ypgao.com/docs/quick-start/) |
| Charles alternative | [docs/charles-alternative.md](./docs/charles-alternative.md) | [Capture docs](https://devpeek.ypgao.com/en/docs/capture/) |
| Param transform | [docs/param-transform.md](./docs/param-transform.md) | [EN](https://devpeek.ypgao.com/en/docs/param-transform/) · [ZH](https://devpeek.ypgao.com/docs/param-transform/) |
| Android companion | [docs/android-app.md](./docs/android-app.md) | [EN](https://devpeek.ypgao.com/en/docs/android-app/) · [ZH](https://devpeek.ypgao.com/docs/android-app/) |
| WebSocket / WS Flow | [docs/websocket.md](./docs/websocket.md) | [EN](https://devpeek.ypgao.com/en/docs/websocket/) · [ZH](https://devpeek.ypgao.com/docs/websocket/) |
| Mobile H5 debugging | [docs/mobile-h5-debugging.md](./docs/mobile-h5-debugging.md) | [EN](https://devpeek.ypgao.com/en/docs/debug-replay/) · [ZH](https://devpeek.ypgao.com/docs/debug-replay/) |

---

## Changelog

Recent release highlights: [CHANGELOG.md](./CHANGELOG.md)

Canonical, version-by-version notes: [devpeek.ypgao.com/changelog](https://devpeek.ypgao.com/en/changelog/)

---

## Feedback

- **Bugs:** [Open an issue](https://github.com/GYPengDev/devpeek/issues/new?template=bug_report.yml)
- **Features:** [Feature request](https://github.com/GYPengDev/devpeek/issues/new?template=feature_request.yml)
- **Questions:** [Discussions](https://github.com/GYPengDev/devpeek/discussions) · [Contact form](https://devpeek.ypgao.com/en/contact/)
- **Security:** [SECURITY.md](./SECURITY.md)

---

## Related

| Repository | Role |
|------------|------|
| [devpeek-site](https://github.com/GYPengDev/devpeek-site) | Official website (Nuxt) |
| [examples/](./examples/) | Config samples index (rules & transforms) |

---

## Who is it for?

Mobile frontend · Hybrid / uni-app · React Native & Flutter WebView · H5 inside native shells · QA engineers doing joint debugging on real devices.

---

## License

DevPeek is **proprietary software**. All rights reserved.

This repository contains documentation, release metadata, and community templates — not application source code.
