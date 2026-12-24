# Relvark on Linux (Ubuntu & All Major Distros)

Relvark runs on 64-bit PCs (x86_64) with a Linux from 2018 or newer: Ubuntu 20.04, Debian 10, Fedora 29 or later, Mint, Pop!_OS, Arch, and servers without a screen. It needs no `sudo` and brings its own Python. ARM computers are not supported yet.

## Quick install

**Any distribution, the AppImage:**
1. Download `Relvark-<version>-x86_64.AppImage` from the [Linux release](../../../releases).
2. Allow it to run: right-click > **Properties**, or `chmod +x Relvark-*.AppImage`.
3. Double-click it. Relvark puts itself in your home folder and in the app menu; you can delete the download afterwards.

**Ubuntu, Debian, Mint:** `relvark_<version>_amd64.deb` from the same page, opened with your software app.

Updates come inside the app. If a new version does not start, the old one comes back.

## Good to know

- **You need** a browser, `git` and `curl`: `sudo apt install -y git curl`.
- **Node.js 20+ without stale Ubuntu `apt` packages or `sudo npm` errors:** Ubuntu's built-in `apt` Node is often too old for `claude`, `codex`, and `opencode`. Clicking **Install AI tools** in Relvark automatically installs Node 22 LTS in user space (`~/.nvm`) and configures `NPM_CONFIG_PREFIX=~/.local`, avoiding `EACCES` permission errors completely.
- **Wayland, X11, and Headless SSH:** On desktop sessions (`$DISPLAY` or `$WAYLAND_DISPLAY`), `relvark` opens your browser automatically via `xdg-open`. On headless SSH servers, it starts cleanly and prints the local URL (pair with Tailscale Serve under **Settings → Phone access** to use from your laptop or phone).
- **Start on Login (`systemd --user` + XDG fallback):** Toggle **Start on login** in Relvark Settings. On Ubuntu/systemd desktops it manages `~/.config/systemd/user/relvark.service`; on containers or non-systemd distros it automatically falls back to `~/.config/autostart/relvark.desktop`.
- **Usage Overlay on Every Device:** Toggle **Usage overlay** in Settings to open the draggable floating Usage HUD (with a **Pop out** button for a compact standalone mini-window).
- **Local AI (NVIDIA CUDA / CPU):** Install your NVIDIA driver (`ubuntu-drivers autoinstall`), then open **Setup → Local AI** to download and test local GGUF models directly into any drive/folder.

## Use Relvark as an MCP Plugin for Your AI Agents

The Linux release ships both the standalone Control Center **and** a ready-to-use MCP server (`relvark-mcp`):

- **Auto-connect to installed AI apps** (Claude Code, Codex, Antigravity, OpenCode, Cursor, Claude Desktop):
  ```bash
  relvark --connect all
  ```
- **Print ready-to-paste MCP config JSON** for any other agent:
  ```bash
  relvark-mcp --print-config
  ```
- **Verify MCP tools & handshake:**
  ```bash
  relvark-mcp --check
  ```

## CLI Commands

| Command | Action |
|---|---|
| `relvark` | Start daemon (if needed) and open Relvark |
| `relvark --background` | Start daemon in background without opening a browser |
| `relvark --status` | Check if running and print the signed local URL |
| `relvark --stop` | Stop the daemon cleanly |
| `relvark --connect all` | Connect Relvark MCP to installed AI apps |
| `relvark-mcp --check` | Self-test MCP server & list tools |

## Uninstall

```bash
relvark --uninstall          # keeps your settings
relvark --uninstall --purge  # removes everything
```
