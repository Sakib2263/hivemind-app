# Hivemind Control on Linux (Ubuntu & All Major Distros)

Hivemind Control runs natively on Linux (Ubuntu 20.04 / 22.04 / 24.04 / 24.10+, Debian 12+, Pop!_OS, Linux Mint, Fedora, Arch, and headless SSH servers) with **zero `sudo` required** and **zero global `pip` packages** (100% PEP 668 compliant on Ubuntu 24.04+).

## Quick Install (1 Minute)

1. Download `HivemindControl-Linux-<version>.tar.gz` from GitHub Releases.
2. Extract and run the per-user installer:
   ```bash
   tar -xzf HivemindControl-Linux-*.tar.gz
   cd hivemind-control-*
   ./install.sh
   ```
3. Launch Hivemind Control from your Ubuntu Applications menu (**Hivemind Control**) or from a terminal:
   ```bash
   hivemind
   ```

## Prerequisites & Tricky Ubuntu Edge Cases Handled Automatically

- **Python 3.10+ (PEP 668 safe):** Hivemind uses Python's standard library only — it never runs global `pip install` and never hits Ubuntu 24.04's `externally-managed-environment` error. On minimal Ubuntu installs, run:
  ```bash
  sudo apt update && sudo apt install -y python3 git curl
  ```
- **Node.js 20+ without stale Ubuntu `apt` packages or `sudo npm` errors:** Ubuntu's built-in `apt` Node is often too old for `claude`, `codex`, and `opencode`. Clicking **Install AI tools** in Hivemind Control automatically installs Node 22 LTS in user space (`~/.nvm`) and configures `NPM_CONFIG_PREFIX=~/.local`, avoiding `EACCES` permission errors completely.
- **Wayland, X11, and Headless SSH:** On desktop sessions (`$DISPLAY` or `$WAYLAND_DISPLAY`), `hivemind` opens your browser automatically via `xdg-open`. On headless SSH servers, it starts cleanly and prints the local URL (pair with Tailscale Serve under **Settings → Phone access** to use from your laptop or phone).
- **Start on Login (`systemd --user` + XDG fallback):** Toggle **Start on login** in Hivemind Settings. On Ubuntu/systemd desktops it manages `~/.config/systemd/user/hivemind-control.service`; on containers or non-systemd distros it automatically falls back to `~/.config/autostart/hivemind-control.desktop`.
- **Usage Overlay on Every Device:** Toggle **Usage overlay** in Settings to open the draggable floating Usage HUD (with a **Pop out** button for a compact standalone mini-window).
- **Local AI (NVIDIA CUDA / CPU):** Install your NVIDIA driver (`ubuntu-drivers autoinstall`), then open **Setup → Local AI** to download and test local GGUF models directly into any drive/folder.

## Use Hivemind as an MCP Plugin for Your AI Agents

The Linux release ships both the standalone Control Center **and** a ready-to-use MCP server (`hivemind-mcp`):

- **Auto-connect to installed AI apps** (Claude Code, Codex, Antigravity, OpenCode, Cursor, Claude Desktop):
  ```bash
  hivemind --connect all
  ```
- **Print ready-to-paste MCP config JSON** for any other agent:
  ```bash
  hivemind-mcp --print-config
  ```
- **Verify MCP tools & handshake:**
  ```bash
  hivemind-mcp --check
  ```

## CLI Commands

| Command | Action |
|---|---|
| `hivemind` | Start daemon (if needed) and open Hivemind Control |
| `hivemind --background` | Start daemon in background without opening a browser |
| `hivemind --status` | Check if running and print the signed local URL |
| `hivemind --stop` | Stop the daemon cleanly |
| `hivemind --connect all` | Connect Hivemind MCP to installed AI apps |
| `hivemind-mcp --check` | Self-test MCP server & list tools |

## Uninstall

```bash
~/.local/share/hivemind-control/uninstall.sh          # keeps your config & secrets
~/.local/share/hivemind-control/uninstall.sh --purge  # removes everything
```
