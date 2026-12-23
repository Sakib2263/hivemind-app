<p align="center">
  <img alt="Relvark, animated logo: a job is handed from one lane to the next" src="assets/logo-animated.svg" width="128">
</p>

<h1 align="center">Relvark</h1>

<p align="center"><b>A whole AI team on your computer, run from one window.</b><br>
One lead AI plans. Free and low-cost AIs do the typing. Tests check every result. You stay in charge.<br>
<sub>Formerly Hivemind.</sub></p>

<div align="center">

[![Download for Windows](https://img.shields.io/badge/Download%20for%20Windows-Installer%20%28.exe%29-4263FF?style=for-the-badge&logo=windows&logoColor=white)](../../releases/latest)
[![Download for Mac](https://img.shields.io/badge/Download%20for%20Mac-Apple%20Silicon%20%28.dmg%29-1D1D1F?style=for-the-badge&logo=apple&logoColor=white)](../../releases/tag/mac-v2026.12.23.6)

</div>

<p align="center"><b>Windows 10/11 (64-bit) and macOS 13+ (Apple Silicon).</b> Beta, free for personal use. No admin rights needed.<br>
<a href="#get-it">Install</a> · <a href="docs/GETTING-STARTED.md">First 10 minutes</a> · <a href="docs/MACOS.md">Mac guide</a> · <a href="docs/MCP.md">Use it inside Claude, Codex and others</a> · <a href="docs/FAQ.md">Questions</a> · <a href="docs/CHANGELOG.md">What's new</a></p>

## What it is
You probably use one AI for everything. It plans, it types, it checks itself, and in the middle of the work it says you reached your limit.

Relvark turns the AI accounts you have, free ones included, into a team. A strong model makes the plan. Other models do the small jobs in the background. Each job has a test, and only work that passes its test counts as done. When a model fails or runs out, the next one takes over.

<p align="center"><img alt="What happens to one task: one AI alone stops at its limit; with Relvark a failed test moves the job to the next model until the test passes" src="assets/one-job.svg" width="900"></p>

## What's new
**2026.12.23.6, for Windows and Mac** ([all changes](docs/CHANGELOG.md))

- **New name and logo.** Hivemind is now Relvark. Settings, keys, chats and projects stay.
- **See the progress.** Each project and chat shows how many jobs are done, what runs now, and why the others wait.
- **Learns from results.** Relvark learns which model finishes each kind of work, and saves plans that are running low.
- **Limits don't stop you.** When a limit is reached or a plan ends, the next model takes over and you get one short note.
- **More free work.** Two more free coding models. Small jobs are shared between the free models that do them well.
- **Mac app renamed too.** The old Hivemind app updates itself to Relvark. The core of the Mac app now runs as native code.

## Who it's for
| Good fit | Why |
|---|---|
| **You keep hitting the limits** of Claude, Codex or Gemini | Your paid plan does the thinking; free models do much of the typing |
| **You want to spend little or nothing** | It works with free accounts only. Paid ones are optional |
| **You build alone** or in a tiny team | Planning, building, reviews and tests run in the background while you do something else |
| **You use several AIs already** | One window for chats, jobs, limits and cost instead of five |
| **You run models on your own computer** | Relvark suggests models that fit your memory and uses them next to the cloud ones |

**Probably not for you** if you only ask a quick question now and then, need a tool for a whole company with user accounts and rules, or need software you may use commercially.

## How it works
<p align="center"><img alt="How Relvark works: you ask, a lead AI plans, jobs go to workers, tests decide" src="assets/how-it-works.svg" width="900"></p>

1. You ask in a chat. The lead AI turns it into small jobs, each with a test.
2. Each job goes to the free or low-cost model that does that kind of work best.
3. The test runs. If it fails, the next model tries.
4. You see every step in Jobs and get a note when something needs you.

**The logo tells you what is going on:**

| <img alt="Waiting" src="assets/state-waiting.svg" width="56"> | <img alt="Working" src="assets/logo-animated.svg" width="56"> | <img alt="Next model takes over" src="assets/state-next-model.svg" width="56"> | <img alt="Passed" src="assets/state-passed.svg" width="56"> |
|:---:|:---:|:---:|:---:|
| Waiting | Working: the job is handed on | A model failed, the next takes over | The test passed |

<sub>Inside the app, the logo in the sidebar moves while work is running.</sub>

## Two ways to use it
<p align="center"><img alt="Two ways to use Relvark" src="assets/two-ways.svg" width="900"></p>

- **Inside the AI app you already use.** Claude Desktop, Claude Code, Codex, Antigravity, OpenCode or Cursor stays your lead. Press **Connect** in **Settings > Connect AI apps**, and it can hand jobs to Relvark. See the [guide](docs/MCP.md).
- **On its own.** Chat, projects, jobs and sign-ins in the Relvark window.

## What you get
| | |
|---|---|
| **Chats and projects** | Chat with Claude, Codex, Antigravity (Gemini) or a local model in any project folder: plan, act or auto, `/` commands, `@file`, voice typing. Only models that are ready are listed; the rest take you to where you connect them. |
| **Background jobs** | Building, reviews, research, image checks and quick answers run side by side. Add a key and Relvark finds the new models by itself. |
| **Tests that decide** | A model saying "done" is not enough. The test has to pass. |
| **Local AI** | Suggests models that fit your computer, downloads and runs them, and unloads them when idle. |
| **Usage and cost** | Limits, tokens, cost and success rate per model and per day, collected all day and kept on your computer. |
| **Phone access** | Private access through Tailscale (free). Alerts through ntfy, Telegram or a webhook. |
| **Looks after itself** | Starts at login, restarts after a crash, updates when idle. On a Mac, an update that does not start is undone. |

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

## How it compares
These tools are good, and they solve different problems. This is where Relvark fits.

| | One AI app<br>(Claude Code, Codex) | Parallel agent apps<br>([Conductor](https://www.conductor.build), [Claude Squad](https://github.com/smtg-ai/claude-squad), [Vibe Kanban](https://github.com/BloopAI/vibe-kanban)) | Model routers<br>([OpenRouter](https://openrouter.ai), [LiteLLM](https://www.litellm.ai)) | **Relvark** |
|---|---|---|---|---|
| **Main idea** | One strong AI does it all | Several agents side by side, you review | One address for many models | A lead plans, workers build, tests decide |
| **Who picks the model** | You, from one company | You, per task | You or an automatic choice, per request | Relvark, by what passed before. You can always name one |
| **When a limit is reached** | You wait or pay more | You switch the agent | Can move to another model | The next model takes over the job |
| **What counts as done** | The AI says so, or you check | You review the changes | An answer came back | The job's test passed |
| **Free models** | Little or none | Through the agents you bring | Many | Used first where they do the job well |

**Where Relvark does better:** it finishes the job instead of only sending a request, it checks the result, it keeps going when one plan runs out, and it shows what every model really delivers on your own work.

**Where the others do better:** Conductor and Vibe Kanban have richer screens for reviewing code changes. Conductor also runs agents in the cloud. Claude Squad is light and lives in the terminal. Claude Squad, Vibe Kanban and LiteLLM are open source; Relvark is free for personal use but not open source. Routers suit your own programs, which Relvark does not.

<sub>From the tools' public pages, December 2026. They change quickly. Is something wrong? Open an issue and we fix it.</sub>

## What we measured
Compared with Claude and Codex alone, Relvark added **about 40% more passed jobs and about 110% more tokens of work** per month on our test PC, at no extra cost.

<p align="center"><img alt="Work capacity per month: 100% with Claude and Codex only, 139% passed jobs and 213% tokens with Relvark" src="assets/capacity.svg" width="900"></p>

| Per month (projected from 27 Oct - 19 Nov 2026) | Claude + Codex only | With Relvark |
|---|---|---|
| Tokens processed by workers | about 170 million | about 360 million (+110%) |
| Jobs that passed their test | about 180 | about 250 (+40%) |
| Extra cost | | $0 (free tiers) |

How we measured: every worker run is logged on the PC with its provider, tokens and test result. We added up 24 days and scaled
to 30. Your numbers depend on your accounts and the kind of work. Free models fail their test more often, so passed jobs grow
less than tokens.

**Not every free model is good at every job.** That is why the test decides. From our own logs, 10-19 Nov 2026 (421 jobs):

| | Jobs | Passed its check |
|---|---|---|
| Codex on a free ChatGPT sign-in | 178 | 79% |
| OpenCode free models | 67 | 52% |
| Antigravity (Gemini) | 13 | 54% |
| Script workers (git, Android builds, screenshots, files) | 81 | 78% |

A job only counts as done when its test passes; a model saying "done" is not enough. Failed tries move to the next model automatically.

One PC, one person's work: take it as an example, not a promise. More results, also the bad ones, are in [Findings](docs/FINDINGS.md).

## Get it
**Windows 10 or 11 (64-bit):** download **`Relvark-Setup-<version>.exe`** from the
[latest release](../../releases/latest) (under **Assets**) and run it.

1. Run the setup file. It installs for your Windows account only, no admin rights needed, in about a minute.
2. Windows may say *"Windows protected your PC"* because this beta is not signed yet. Click **More info -> Run anyway**.
3. Relvark opens. In **Setup**, install the tools you want with one click, then add a free key (OpenCode Zen or Groq)
   or sign in to the AI accounts you already have. Everything else is optional.

Check the download (optional): its SHA-256 is in `SHA256SUMS.txt` on the same release page. In PowerShell:
`Get-FileHash .\Relvark-Setup-<version>.exe`.
Updates: Relvark tells you when a newer version is out and updates itself in one click; your settings, keys and projects stay. The previous version stays on the Releases page if you ever need to go back. Uninstall from Windows Settings -> Apps.

**Mac with Apple Silicon (M1 or newer), macOS 13 or newer:** download **`Relvark-<version>-arm64.dmg`** from the [Mac release](../../releases/tag/mac-v2026.12.23.6).

1. Open it, drag Relvark onto Applications, and open it from there.
2. macOS says it can't check the app, because this beta is not signed with Apple yet. Click **Done**, then **System Settings > Privacy & Security > Open Anyway**. You do this once.
3. It lives in the menu bar and opens its window. More in the [Mac guide](docs/MACOS.md).

**You have Hivemind on your Mac?** Use the update inside the app. Everything stays.

**Linux:** there is no download under the new name yet. It comes with a later release. The [Linux guide](docs/LINUX.md) is ready for it.

**Next:** [your first 10 minutes](docs/GETTING-STARTED.md).

## Your data
- Relvark runs on your computer. There is no Relvark server and no Relvark account.
- Keys, chats and usage history are stored on your computer only.
- **The AI you use sees what you give it.** A job that runs on a cloud model sends its instructions and the files it needs to that provider, under that provider's terms. Some free models may use your text for training, so check their terms. For private work, use a local model or a provider you trust.
- Phone access goes through your own private Tailscale network.

## Good to know
- This is a beta. It is not signed with Microsoft or Apple yet, so both ask once if you trust it. Checksums are on each release page.
- AI models make mistakes, and a test only finds what it tests. Keep your project in Git and look at important changes yourself.
- Claude's 5-hour and weekly limits show "?" on a Mac. Tokens are still counted.

[Requirements](docs/REQUIREMENTS.md) · [First 10 minutes](docs/GETTING-STARTED.md) · [Mac guide](docs/MACOS.md) · [Linux guide](docs/LINUX.md) · [Connect AI apps](docs/MCP.md) · [Questions and fixes](docs/FAQ.md) · [Findings](docs/FINDINGS.md) · [What's new](docs/CHANGELOG.md)

## Licence
Free for personal and other noncommercial use under the PolyForm Noncommercial License 1.0.0 ([LICENSE](LICENSE)).
Copyright (c) 2026 Sakib Hasan.
