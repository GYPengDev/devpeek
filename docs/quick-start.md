# Quick start checklist

A **5-minute checklist** for your first DevPeek session. For screenshots, videos, and certificate walkthroughs, use the [full quick-start guide on the website](https://devpeek.ypgao.com/en/docs/quick-start/) ([中文](https://devpeek.ypgao.com/docs/quick-start/)).

The window is **Capture / Debug** work modes in the title bar, a request list on the left, details in the center, and closable tools on the right — not a feature sidebar.

---

## Before you begin

- Windows or macOS with DevPeek installed ([download](https://devpeek.ypgao.com/))
- Phone and computer on the **same Wi‑Fi** (or routable LAN) if you capture a device
- A target H5 page or API you are **authorized** to debug

---

## Step 1 — Start the proxy

1. Launch DevPeek (the tray launcher stays running after you close the window).
2. Confirm the proxy is listening (default port **8888**; shown in the title bar).
3. Click the **LAN IP** in the title bar to copy `IP:port`.

Menus: **Proxy** (recording, SSL, throttling, rules), **View** (Capture / Debug and right-side panels), **Settings** (preferences, certificates, import/export), **About**.

**Sanity check:** With system proxy enabled on this computer, browse locally — you should see requests in the Capture list.

---

## Step 2 — Send a client into the proxy

Pick one path:

**This computer**

Enable **Set as system proxy** from the Proxy menu.

**Android (1.4.0 Beta, preferred on phones)**

Open the right-rail **Phone** panel and scan the pairing QR in the companion app. Approve the system VPN. You do **not** need to edit Wi‑Fi proxy.

Full path: [Android companion](./android-app.md) · [Website](https://devpeek.ypgao.com/en/docs/android-app/)

**iOS / fallback**

On the phone Wi‑Fi settings, set HTTP proxy to manual:

```text
Host: <your computer LAN IP>
Port: 8888
```

Each device appears as its own **client tab** (by IP).

---

## Step 3 — Trust the CA & enable decrypt

1. Install the DevPeek root CA on the **same device that sends traffic**.
   - Desktop: Settings → certificate management (wizard / one-click).
   - Android companion (after connect): **Settings → Install certificate**.
   - iOS: install the profile, then enable full trust under Certificate Trust Settings.
   - QR download still works for browsers that are not using the Android app.
2. Open **Proxy → SSL proxy settings**.
   - **Include** the hosts you want to decrypt (`*`, `*.example.com`, `*api*`).
   - **Exclude** hosts that should stay tunnels (certificate mismatch, pinning, or sites you do not want to decrypt). Exclude wins when both match.

**Sanity check:** Browse HTTPS on that device. You should see decrypted method/URL/body — not endless `CONNECT` tunnels with empty bodies.

Stuck here? [Proxy & SSL docs](https://devpeek.ypgao.com/en/docs/proxy-ssl/) · [Install guide](https://devpeek.ypgao.com/en/docs/install/)

---

## Step 4 — Work in Capture

Stay on the **Capture** work mode (title-bar switch):

- Select the client tab.
- Click a request on the **left** → inspect Overview / Headers / Body in the **center** (read-only).
- Search URL, Host, or response body; pin important rows; filter by protocol / method / content type.
- Right-click a row to create Mock, param transform, or a forward rule from that request.
- Need to change a parameter and send again? Open **Debug API** (details **Debug** button, list context menu, or `R`) — a **bottom drawer**, not a permanent module.

Next: [Param transform](./param-transform.md) if fields are still encrypted at the app layer.

WebSocket / WSS sessions sit under the HTTP list. Multi-turn mocks: [WebSocket & WS Flow](./websocket.md).

---

## Step 5 — Debug a mobile page (optional)

When the page is HTML served through the proxy:

1. Switch the title bar (or **View** menu) to **Debug**.
2. Select the same phone client tab.
3. Refresh the page on the phone.

DevPeek mirrors the page and opens **built-in** Elements / Console / Network / Session panels — not desktop Chrome DevTools.

Guide: [Mobile H5 debugging](./mobile-h5-debugging.md) · [Website](https://devpeek.ypgao.com/en/docs/debug-replay/)

---

## Common blockers

| Symptom | Likely cause |
|---------|----------------|
| No requests at all | Wrong LAN IP, firewall, AP isolation, or Android VPN not approved |
| Only `CONNECT`, no body | CA not trusted, host missing from include, or host hit the exclude list |
| HTTPS works in Chrome but not in an Android app | That app rejects user CAs or pins certificates |
| Debug stuck on “waiting for device” | Page not injectable HTML, or SSL/proxy prerequisites not met |
| HTTPS works on PC but not phone | Phone CA install incomplete (especially iOS trust step) |

More: [FAQ on website](https://devpeek.ypgao.com/en/docs/faq/)

---

## What’s next?

- Encrypted JSON fields → [Param transform](./param-transform.md)
- Android scan + file transfer → [Android companion](./android-app.md)
- Compare with Charles/Fiddler → [Charles alternative](./charles-alternative.md)
- Example configs → [examples/](../examples/)
- WebSocket Flow → [websocket.md](./websocket.md)
