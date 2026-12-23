# Using Relvark as an MCP Server / Agent Plugin

Relvark works in **two modes** out of the box:

1. **Standalone Control Center App** — open Relvark in its own window for chat, projects, jobs, usage analytics, and Local AI management.
2. **MCP Server / Agent Plugin (`relvark-mcp`)** — connect Relvark directly into your favorite AI coding agent so that agent can delegate background jobs to free/low-cost/local models, vet plans, check status, and manage local GGUF models over standard MCP (Model Context Protocol, stdio JSON-RPC).

## Supported AI Agents

| Agent | Auto-Connect Supported | Config File |
|---|---|---|
| **Claude Desktop** | Yes | `claude_desktop_config.json` (Store/MSIX, AppData, macOS, Linux) |
| **Claude Code** | Yes | `~/.claude.json` |
| **Codex CLI** | Yes | `~/.codex/config.toml` |
| **Antigravity** | Yes (Native Plugin) | `~/.gemini/config/plugins/relvark/` (`plugin.json`, `mcp_config.json`, `rules/AGENTS.md`, `skills/relvark-lead/SKILL.md`) |
| **OpenCode** | Yes | `~/.config/opencode/opencode.json` |
| **Cursor** | Yes | `~/.cursor/mcp.json` |
| **Any other MCP client** | Yes (`--print-config`) | Standard `mcpServers.relvark` JSON |

## Option 1: One-Click Connect (Inside Relvark)

1. Open **Relvark**.
2. Go to **Settings -> Connect AI apps** (or **Skills & tools -> MCP servers & plugins**).
3. Click **Connect** next to any installed agent. Restart that agent once to load the `relvark` tools.

On a Mac this is the way to connect.

## Option 2: Connect from the Terminal (Windows & Linux)

**Linux:**
```bash
# Auto-connect all detected AI apps (Claude Code, Codex, Antigravity, OpenCode, Cursor, Claude Desktop)
relvark --connect all

# Connect a single app
relvark --connect cursor

# Verify the MCP server & list all 14 tools
relvark-mcp --check

# Print ready-to-paste JSON for any custom MCP client
relvark-mcp --print-config
```

**Windows (PowerShell / Command Prompt):**
Inside your install folder (`%LOCALAPPDATA%\Relvark` by default):
```powershell
.\relvark-mcp.cmd --connect all
.\relvark-mcp.cmd --check
.\relvark-mcp.cmd --print-config
```

## Native Antigravity Plugin (Lead + All Workers)

Connecting **Antigravity** (from **Settings -> Connect AI apps**, `relvark --connect antigravity`, or `relvark-mcp --connect antigravity`) installs Relvark as a first-class native **Antigravity Plugin** under `~/.gemini/config/plugins/relvark/` (on Windows + WSL, it automatically installs to your Windows `%USERPROFILE%\.gemini\config\plugins\relvark\` using native Windows Python):

- **MCP Server (`relvark`):** Exposes all 14 tools with `relvark_status`, `relvark_models`, `relvark_submit_job`, `relvark_job`, and `relvark_jobs` eager-loaded for instant Lead orchestration.
- **Lead Rules (`rules/AGENTS.md`) & Skill (`skills/relvark-lead/SKILL.md`):** Teaches Antigravity models how to inspect live workers (`relvark_models`), route tasks by kind or explicit provider (`codex`, `claude`, `opencode:free2`, `opencode:local`, `ask:home`, `ask:groq`), isolate edits (`isolate: true`), poll in batches (`relvark_job(ids=[...])`), and call Local AI, ComfyUI SDXL, and web search directly.
- **Clean Toggle:** Manage or toggle the entire bundle as a single plugin inside Antigravity's **Customizations / Plugins** panel.

## Option 3: Manual MCP JSON Config

Every release ships `plugin.json` and `mcp_config.json` in the install folder. To add Relvark manually to any MCP client (Cursor, Claude Desktop, Antigravity, Windsurf, Cline, etc.), paste the output of `relvark-mcp --print-config`:

**Linux example:**
```json
{
  "mcpServers": {
    "relvark": {
      "command": "/home/<you>/.local/bin/relvark-mcp",
      "args": []
    }
  }
}
```

**Windows example:**
```json
{
  "mcpServers": {
    "relvark": {
      "command": "C:\\Users\\<you>\\AppData\\Local\\Relvark\\relvark-mcp.cmd",
      "args": []
    }
  }
}
```

## Tools Exposed by the Relvark MCP Server

| Tool | What it does |
|---|---|
| `relvark_status` | Relay status, running/waiting jobs, and recent outcomes |
| `relvark_submit_job` | Queue a background coding, review, research, or verification job on free/low-cost/local workers |
| `relvark_job` | Inspect one or more job records (supports batched `ids` with head/tail folding) |
| `relvark_jobs` | List recent jobs filtered by status |
| `relvark_cancel_job` | Cancel a queued or running job cleanly |
| `relvark_models` | List configured providers, free/paid workers, and health status |
| `relvark_plan_vet` | Run a cross-vendor read-only plan review before coding |
| `relvark_local_status` | Inspect local AI hardware, installed GGUF models, and running llama-server status |
| `relvark_local_download` | Track, pause, resume, or start Hugging Face GGUF downloads into any folder |
| `relvark_local_test` | Benchmark local AI token speed, tool calling, and free VRAM/RAM |
| `relvark_web_search` | Search the public web with zero API keys (DuckDuckGo + Wikipedia fallback) |
| `relvark_web_fetch` | Fetch and extract clean readable text from any public `http(s)` URL |
| `relvark_generate_image` | Generate photorealistic images locally via ComfyUI SDXL (auto GPU handoff + `./out/` preview) |
| `relvark_inspect_image` | Analyze local images using Local AI multimodal vision (`mmproj`) |

## Privacy & Security

- Relvark MCP runs **100% locally over stdio** on your machine — no external Relvark cloud or telemetry.
- API keys stay in your local `config/keys.env` and are never printed into MCP tool responses.
- You can disconnect any agent cleanly at any time with `relvark-mcp --disconnect <app|all>` or from **Settings -> Connect AI apps**.
