<p align="center">
  <img alt="Hivemind Control" src="assets/logo-512.png" width="112">
</p>

<h1 align="center">Hivemind Control</h1>

<p align="center"><b>A whole AI team on your PC, run from one window.</b><br>
One lead AI plans. Free and low-cost AIs do the typing. Scripts check every result. You stay in charge.</p>

<p align="center">

[![Download for Windows](https://img.shields.io/badge/Download%20for%20Windows-Installer%20%28.exe%29-F5A524?style=for-the-badge&logo=windows&logoColor=white)](../../releases/latest)
[![Download for Mac](https://img.shields.io/badge/Download%20for%20Mac-Apple%20Silicon%20%28.dmg%29-1D1D1F?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/Sakib2263/hivemind-app/raw/mac/Hivemind-2026.12.22.5-arm64.dmg)
[![Download for Linux](https://img.shields.io/badge/Download%20for%20Linux-Ubuntu%20%2F%20All%20Distros%20%28.tar.gz%29-E95420?style=for-the-badge&logo=linux&logoColor=white)](../../releases/latest)

</p>

<p align="center"><b>Windows 10/11 (64-bit), macOS 13+ (Apple Silicon) &amp; Linux (Ubuntu 20.04–24.04+, Debian, Fedora, Arch).</b> Also works as an <b>MCP / Agent Plugin</b> for Claude Desktop, Claude Code, Codex, Antigravity, OpenCode &amp; Cursor.<br>
No admin rights or sudo needed. <a href="#get-it">Install steps</a> · <a href="docs/MACOS.md">Mac guide</a> · <a href="docs/LINUX.md">Linux guide</a></p>

<p align="center"><img alt="How Hivemind works" src="assets/how-it-works.svg" width="900"></p>

## Two ways to use it
<p align="center"><img alt="Two ways to use Hivemind" src="assets/two-ways.svg" width="900"></p>

- **As an MCP plugin inside your AI app.** Keep working in Claude Desktop, Claude Code, Codex, Antigravity, OpenCode, or Cursor as your lead. Every release includes `hivemind-mcp` + `plugin.json` / `mcp_config.json` (one-click **Connect** in Settings, or `hivemind --connect all` / `hivemind-mcp --print-config`). Hivemind runs the worker engine in the background, hands jobs to the right models, tracks limits and usage, and tells you when something needs you.
- **Hivemind alone.** Do everything in the Hivemind window: chat, projects and jobs. Sign in to providers and add API keys from
  the **AI models** screen; Hivemind finds the new models and starts using them.

## How much more you get
<p align="center"><img alt="Work capacity per month" src="assets/capacity.svg" width="900"></p>

Compared with using Claude and Codex alone, Hivemind added **about 40% more passed jobs and about 110% more tokens of work** per
month on our test PC, at no extra cost. The extra work came from free models (OpenCode free models, Gemini, Groq and others)
that would otherwise sit unused.

| Per month (projected from 27 Oct - 19 Nov 2026) | Claude + Codex only | With Hivemind |
|---|---|---|
| Tokens processed by workers | about 170 million | about 360 million (+110%) |
| Jobs that passed their test | about 180 | about 250 (+40%) |
| Extra cost | | $0 (free tiers) |

How we measured: every worker run is logged on the PC with its provider, tokens and test result. We added up 24 days and scaled
to 30. Your numbers depend on your accounts and the kind of work. Free models fail their test more often, so passed jobs grow
less than tokens.

## Why it costs less
Premium AI time is the scarce part. Hivemind spends it on planning and judging, and hands the building to free models and plain scripts.
From our own logs, 10-19 Nov 2026 (421 jobs):

| | Jobs | Passed its check |
|---|---|---|
| Codex on a free ChatGPT sign-in | 178 | 79% |
| OpenCode free models | 67 | 52% |
| Antigravity (Gemini) | 13 | 54% |
| Script workers (git, Android builds, screenshots, files) | 81 | 78% |

A job only counts as done when its test passes; a model saying "done" is not enough. Failed tries move to the next model automatically.
A measured side-by-side against a single premium agent is in progress and will be published with its method.

## What you get
| | |
|---|---|
| **Chats and projects** | Chat with Claude, Codex, Antigravity (Gemini) or a local model in any project folder: plan, act or auto, `/` commands, `@file`, voice typing. Only models that are ready are listed; the rest take you to where you connect them. |
| **The worker engine** | Jobs run in the background on the best free model for each task: building, reviews, research, image checks, image generation, quick answers. New providers you add a key for are found and used automatically. |
| **Checks that decide** | Every job carries a test. Fresh-eyes reviews check job instructions before work starts, and screenshots of every screen catch layout bugs. |
| **Local AI** | Suggests models that fit your computer's memory, downloads and runs them, and unloads them when idle. |
| **Usage and cost** | Limits, day-by-day tokens, cost and success rate per model, collected all day and kept on your PC. |
| **AI models and setup** | One row per provider: sign in, add a key, see what it is used for. Checks with one fix button per problem. |
| **Phone access** | Use it from your phone privately through Tailscale (free). Nothing is opened to the internet. Push alerts through ntfy, Telegram or a webhook. |
| **Looks after itself** | Starts at login, restarts after a crash and updates itself when idle, with patch notes. On a Mac, an update that does not start is undone. |

## A quick tour
All screenshots use the app's sample-data mode. No real projects or files are shown.

**Home.** What is running, waiting and done, at a glance. Each job is one cell in the comb.

<img alt="Home screen" src="assets/shots/home-dark.png" width="900">

**Chat.** Ask your lead AI to plan or act, in any project folder. Pick the model and effort.

<img alt="Chat screen" src="assets/shots/chats-dark.png" width="900">

**Jobs.** Every background job with its worker, state and time. Retry or cancel from the row.

<img alt="Jobs screen" src="assets/shots/jobs-dark.png" width="900">

**Usage.** Limits left for each provider, plus tokens, cost and success rate day by day.

<img alt="Usage screen" src="assets/shots/usage-dark.png" width="900">

**AI models.** One row per provider, connected and best first. Sign in or add a key in one click.

<img alt="AI models screen" src="assets/shots/ai-models-dark.png" width="900">

**Light theme.** Every screen has a light and a dark theme.

<img alt="Home screen, light theme" src="assets/shots/home-light.png" width="900">

## How a job runs
1. You ask in a chat. The lead AI turns the request into small jobs, each with a test.
2. Each job goes to the best free or low-cost model for that kind of work.
3. The test runs. If it fails, the job moves to the next model on its own.
4. Only passed work counts as done. You see every step in Jobs and get a note when something needs you.

## Your data stays yours
- Everything runs on your own computer. There is no Hivemind server.
- Keys are stored on your PC only, never in chats, files or logs.
- Usage history is kept locally and is never uploaded.
- Phone access goes through your own private Tailscale network.

## Case study: one UI rebuild, start to finish
The Usage, AI models and Jobs screens were rebuilt in one session: 6 planned jobs, 13 runs and 14 model tries in 52 minutes of
worker time. 7 runs passed on the first check; the rest were caught by the checks (wrong expectations, a broken plan file) and
re-run, with no bad change shipped. The lead AI wrote the plan and reviewed results; it typed almost none of the code.

## Get it
**Windows 10 or 11 (64-bit):** download **`HivemindControl-Setup-<version>.exe`** from the
[latest release](../../releases/latest) (under **Assets**) and run it.

1. Run the setup file. It installs for your Windows account only, no admin rights needed, in about a minute.
2. Windows may say *"Windows protected your PC"* because this beta is not signed yet. Click **More info -> Run anyway**.
3. Hivemind Control opens. In **Setup**, install the tools you want with one click, then add a free key (OpenCode Zen or Groq)
   or sign in to the AI accounts you already have. Everything else is optional.

Check the download (optional): its SHA-256 is in `SHA256SUMS.txt` on the same release page. In PowerShell:
`Get-FileHash .\HivemindControl-Setup-<version>.exe`.
Updates: Hivemind Control tells you when a newer version is out and updates itself in one click; your settings, keys and projects stay. The previous version stays on the Releases page if you ever need to go back. Uninstall from Windows Settings -> Apps.

**Mac (Apple Silicon, macOS 13 or newer, beta):** download **`Hivemind-<version>-arm64.dmg`** from the [Mac download](https://github.com/Sakib2263/hivemind-app/raw/mac/Hivemind-2026.12.22.5-arm64.dmg).

1. Open it and drag Hivemind onto Applications, then open it from there.
2. macOS says it can't check the app, because this beta is not signed with Apple yet. Click **Done**, then **System Settings > Privacy & Security > Open Anyway**. You do this once.
3. Hivemind lives in the menu bar and opens its window. Full [Mac guide](docs/MACOS.md).

**Linux (Ubuntu 20.04 / 22.04 / 24.04+, Debian, Fedora, Arch — x86_64 & ARM64):** download **`HivemindControl-Linux-<version>.tar.gz`** from the [latest release](../../releases/latest), extract, and run `./install.sh` (no `sudo`, PEP 668 safe, Python 3.10+ stdlib only). See the full [Linux install & troubleshooting guide](docs/LINUX.md).

**Use as an MCP / Agent Plugin (Windows & Linux):** open **Settings -> Connect AI apps** (or run `hivemind --connect all` / `hivemind-mcp --print-config` / `hivemind-mcp --check`). See the full [MCP & Agent Plugin guide](docs/MCP.md).

- [Requirements](docs/REQUIREMENTS.md) · [Mac guide](docs/MACOS.md) · [Linux guide](docs/LINUX.md) · [MCP & Plugin guide](docs/MCP.md) · [Questions and fixes](docs/FAQ.md) · [What's new](docs/CHANGELOG.md)

## Licence
Free for personal and other noncommercial use under the PolyForm Noncommercial License 1.0.0 ([LICENSE](LICENSE)).
Copyright (c) 2026 Sakib Hasan.
