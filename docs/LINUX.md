# Relvark on Linux (Ubuntu & All Major Distros)

> **No Linux file in the current release yet.** The first one under the new name comes with a later release. The steps below are for that file.

Relvark runs natively on Linux (Ubuntu 20.04 / 22.04 / 24.04 / 24.10+, Debian 12+, Pop!_OS, Linux Mint, Fedora, Arch, and headless SSH servers) with **zero `sudo` required** and **zero global `pip` packages** (100% PEP 668 compliant on Ubuntu 24.04+).

## Quick Install (1 Minute)

1. Download `Relvark-Linux-<version>.tar.gz` from GitHub Releases.
2. Extract and run the per-user installer:
   ```bash
   tar -xzf Relvark-Linux-*.tar.gz
   cd relvark-*
   ./install.sh
   ```
3. Launch Relvark from your Ubuntu Applications menu (**Relvark**) or from a terminal:
   ```bash
   relvark
   ```

## Prerequisites & Tricky Ubuntu Edge Cases Handled Automatically

- **Python 3.10+ (PEP 668 safe):** Relvark uses Python's standard library only — it never runs global `pip install` and never hits Ubuntu 24.04's `externally-managed-environment` error. On minimal Ubuntu installs, run:
  ```bash
  sudo apt update && sudo apt install -y python3 git curl
  ```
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
~/.local/share/relvark/uninstall.sh          # keeps your config & secrets
~/.local/share/relvark/uninstall.sh --purge  # removes everything
```
