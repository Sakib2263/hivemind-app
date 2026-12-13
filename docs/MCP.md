# Using Hivemind Control as an MCP Server / Agent Plugin

Every Hivemind Control release (Windows and Linux) works in **two modes** out of the box:

1. **Standalone Control Center App** — open Hivemind Control in its own window for chat, projects, jobs, usage analytics, and Local AI management.
2. **MCP Server / Agent Plugin (`hivemind-mcp`)** — connect Hivemind directly into your favorite AI coding agent so that agent can delegate background jobs to free/low-cost/local models, vet plans, check status, and manage local GGUF models over standard MCP (Model Context Protocol, stdio JSON-RPC).

## Supported AI Agents

| Agent | Auto-Connect Supported | Config File |
|---|---|---|
| **Claude Desktop** | Yes | `claude_desktop_config.json` (Store/MSIX, AppData, macOS, Linux) |
| **Claude Code** | Yes | `~/.claude.json` |
| **Codex CLI** | Yes | `~/.codex/config.toml` |
| **Antigravity** | Yes (Native Plugin) | `~/.gemini/config/plugins/hivemind/` (`plugin.json`, `mcp_config.json`, `rules/AGENTS.md`, `skills/hivemind-lead/SKILL.md`) |
| **OpenCode** | Yes | `~/.config/opencode/opencode.json` |
| **Cursor** | Yes | `~/.cursor/mcp.json` |
| **Any other MCP client** | Yes (`--print-config`) | Standard `mcpServers.hivemind` JSON |

## Option 1: One-Click Connect (Inside Hivemind Control)

1. Open **Hivemind Control**.
2. Go to **Settings -> Connect AI apps** (or **Skills & tools -> MCP servers & plugins**).
3. Click **Connect** next to any installed agent. Restart that agent once to load the `hivemind` tools.

## Option 2: Connect from the Terminal (Windows & Linux)

**Linux:**
```bash
# Auto-connect all detected AI apps (Claude Code, Codex, Antigravity, OpenCode, Cursor, Claude Desktop)
hivemind --connect all

# Connect a single app
hivemind --connect cursor

# Verify the MCP server & list all 14 tools
hivemind-mcp --check

# Print ready-to-paste JSON for any custom MCP client
hivemind-mcp --print-config
```

**Windows (PowerShell / Command Prompt):**
Inside your install folder (`%LOCALAPPDATA%\Hivemind` by default):
```powershell
.\hivemind-mcp.cmd --connect all
.\hivemind-mcp.cmd --check
.\hivemind-mcp.cmd --print-config
```

## Native Antigravity Plugin (Lead + All Workers)

Connecting **Antigravity** (from **Settings -> Connect AI apps**, `hivemind --connect antigravity`, or `hivemind-mcp --connect antigravity`) installs Hivemind as a first-class native **Antigravity Plugin** under `~/.gemini/config/plugins/hivemind/` (on Windows + WSL, it automatically installs to your Windows `%USERPROFILE%\.gemini\config\plugins\hivemind\` using native Windows Python):

- **MCP Server (`hivemind`):** Exposes all 14 tools with `hivemind_status`, `hivemind_models`, `hivemind_submit_job`, `hivemind_job`, and `hivemind_jobs` eager-loaded for instant Lead orchestration.
- **Lead Rules (`rules/AGENTS.md`) & Skill (`skills/hivemind-lead/SKILL.md`):** Teaches Antigravity models how to inspect live workers (`hivemind_models`), route tasks by kind or explicit provider (`codex`, `claude`, `opencode:free2`, `opencode:local`, `ask:home`, `ask:groq`), isolate edits (`isolate: true`), poll in batches (`hivemind_job(ids=[...])`), and call Local AI, ComfyUI SDXL, and web search directly.
- **Clean Toggle:** Manage or toggle the entire bundle as a single plugin inside Antigravity's **Customizations / Plugins** panel.

## Option 3: Manual MCP JSON Config

Every release ships `plugin.json` and `mcp_config.json` in the install folder. To add Hivemind manually to any MCP client (Cursor, Claude Desktop, Antigravity, Windsurf, Cline, etc.), paste the output of `hivemind-mcp --print-config`:

**Linux example:**
```json
{
  "mcpServers": {
    "hivemind": {
      "command": "/home/<you>/.local/bin/hivemind-mcp",
      "args": []
    }
  }
}
```

**Windows example:**
```json
{
  "mcpServers": {
    "hivemind": {
      "command": "C:\\Users\\<you>\\AppData\\Local\\Hivemind\\hivemind-mcp.cmd",
      "args": []
    }
  }
}
```

## Tools Exposed by the Hivemind MCP Server

| Tool | What it does |
|---|---|
| `hivemind_status` | Relay status, running/waiting jobs, and recent outcomes |
| `hivemind_submit_job` | Queue a background coding, review, research, or verification job on free/low-cost/local workers |
| `hivemind_job` | Inspect one or more job records (supports batched `ids` with head/tail folding) |
| `hivemind_jobs` | List recent jobs filtered by status |
| `hivemind_cancel_job` | Cancel a queued or running job cleanly |
| `hivemind_models` | List configured providers, free/paid workers, and health status |
| `hivemind_plan_vet` | Run a cross-vendor read-only plan review before coding |
| `hivemind_local_status` | Inspect local AI hardware, installed GGUF models, and running llama-server status |
| `hivemind_local_download` | Track, pause, resume, or start Hugging Face GGUF downloads into any folder |
| `hivemind_local_test` | Benchmark local AI token speed, tool calling, and free VRAM/RAM |
| `hivemind_web_search` | Search the public web with zero API keys (DuckDuckGo + Wikipedia fallback) |
| `hivemind_web_fetch` | Fetch and extract clean readable text from any public `http(s)` URL |
| `hivemind_generate_image` | Generate photorealistic images locally via ComfyUI SDXL (auto GPU handoff + `./out/` preview) |
| `hivemind_inspect_image` | Analyze local images using Local AI multimodal vision (`mmproj`) |

## Privacy & Security

- Hivemind MCP runs **100% locally over stdio** on your machine — no external Hivemind cloud or telemetry.
- API keys stay in your local `config/keys.env` and are never printed into MCP tool responses.
- You can disconnect any agent cleanly at any time with `hivemind-mcp --disconnect <app|all>` or from **Settings -> Connect AI apps**.
