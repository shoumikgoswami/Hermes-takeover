# Takeover

**When your agent hits a step only you should do, it asks; you tap Take over, do it, and hand back.**

Signing in, typing a password, approving an app (OAuth/consent), entering 2FA, clearing a CAPTCHA, confirming a payment — Hermes stops and calls `request_takeover()`. A banner with a one-tap **Take over** button appears on every page of **hermes-webui**, the **Hermes dashboard**, and **Hermes Desktop** (works from a phone). One tap opens the live view of the agent's Chrome and gives you control. Do the step, tap **Hand back**. The agent continues, signed in.

One native Hermes plugin. No tunnel, no reverse proxy, no extra port, no config to write.

> **Heads up:** Takeover's lease is a tool-level fence, not an OS boundary. While you hold control the agent's browser tools are paused, but the browser itself is the agent's — a determined agent could still reach it through `terminal` or code execution. Don't type a secret you wouldn't trust the agent with.

![Takeover demo — banner → Take over → live Chrome view → Hand back](https://raw.githubusercontent.com/shoumikgoswami/Hermes-takeover/main/docs/takeover-demo.gif)

## Install

### Prerequisites

- **Hermes with Bot Desktop** (`tools.bot_desktop`)
- **Linux host** (Bot Desktop is Linux-only)
- **Root without a password** (first run installs TigerVNC + Xfce via Hermes's installer; if your host needs sudo, Takeover shows the exact command and a **Run setup** button)
- **hermes-webui with a password set** (WebUI only grants extension services when auth is on)

```bash
hermes plugins install shoumikgoswami/Hermes-takeover --enable
```

**After install:** Reload WebUI once → open **Screen** → tap **Allow Takeover** → **Approve** on the highlighted row → wait ~1 minute while the screen sets itself up (progress shown). Every Screen state tells you what to do next and shows the button for it.

Remove anytime: `hermes plugins remove takeover` — its service and the Screen page disappear within seconds.

## What you see

| Surface | What appears |
|---------|--------------|
| **hermes-webui** | **Screen** button in side rail (phone: bottom nav); banner on every page with **Take over** / **Just watch**; **Takeover** card in Settings → Plugins with live status. |
| **Hermes dashboard** | **Screen** tab + same banner. Restart dashboard once if already running. |
| **Hermes Desktop** | In-app alert, native notification, status-bar chip, palette command. Take over in Desktop's own **Screen** pane. |
| **Terminal / messaging** | Agent messages you first (what it needs, where to go), then waits. Open WebUI, dashboard, or Desktop to take over. |

## How it works (30-second version)

```
agent → request_takeover → takeover_core (lease, setup, fence)
                                    ├─ hermes-webui: noVNC over long-poll HTTP (rides your WebUI auth, no extra port)
                                    ├─ dashboard: real WebSocket (single-use ticket)
                                    ├─ Desktop: plugin_events → Desktop's own Screen pane
                                    └─ Bot Desktop lease file ↔ loopback sidecar (127.0.0.1:17901) ↔ Xvnc ↔ agent's Chrome
```

While you hold control, Takeover vetoes every `browser_*` tool and `computer_use` for that profile (opt out: `fence_browser_tools: false`). The agent can still reach the browser via `terminal` / code execution — hence the security warning above.

## Configuration (all optional)

```bash
hermes config set plugins.entries.takeover.settings.auto_install false      # disable auto package install + headed browser
hermes config set plugins.entries.takeover.settings.webui_integration false # don't touch hermes-webui
hermes config set plugins.entries.takeover.settings.webui_auto_approve true # auto-grant WebUI service consent once
hermes config set plugins.entries.takeover.settings.fence_browser_tools false # don't pause browser tools during takeover
hermes config set plugins.entries.takeover.settings.takeover_hints false     # disable "call request_takeover" nudges
```

## CLI & chat

```bash
hermes takeover status | setup | screen | release | webui [--remove]
# or in any chat:
/takeover
```

## Security model (tl;dr)

- WebUI sidecar only answers requests carrying the per-extension token WebUI mints after **your** consent (re-read every request). Binds 127.0.0.1 only.
- Server-side RFB filter drops input unless the lease says *this* viewer holds it; view-only is enforced server-side, not just in UI.
- Lease is a tool fence, not an OS boundary. The agent's browser is still the agent's — see warning at top.
- Logs never contain tickets, session IDs, viewer IDs, keystrokes, or frames.
- Plugin runs with your user permissions. Only privileged action: package install via Hermes's Bot Desktop installer (no custom escalation code).

## Requirements & limits

- Hermes with Bot Desktop (`tools.bot_desktop`) — plugin verifies symbols, warns on update.
- Dashboard: keep `plugins.isolation: process` (default).
- Agent's browser must be headed and started *after* setup (headless Chrome shows empty desktop).
- hermes-webui: authentication must be on.
- Linux only (Bot Desktop is Linux-only).

## Full docs

Deep-dive docs are coming soon (architecture, security threat model, Desktop wiring, testing). For now the CLI help covers configuration:

```bash
hermes takeover --help
hermes takeover status --help
```

## Feedback

Ideas, bugs, or questions: tag `@shoumikgoswami` on X or mail [`takeover@shoumikgoswami.com`](mailto:takeover@shoumikgoswami.com). Or open an issue on this repo.

---

Licenses: MIT; bundles noVNC 1.6.0 (MPL-2.0) and pako (MIT) under `dashboard/dist/novnc/`.