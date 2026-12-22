# Hivemind on a Mac

**Works on:** Macs with Apple Silicon (M1 or newer), macOS 13 or newer. An Intel version is not available yet.

## Install
1. Download **`Hivemind-<version>-arm64.dmg`** from the [Mac download](https://github.com/Sakib2263/hivemind-app/raw/mac/Hivemind-2026.12.22.5-arm64.dmg).
2. Open it and drag **Hivemind** onto **Applications**.
3. Open Hivemind from Applications. macOS says it can't check the app, because this beta is not signed with Apple yet. Click **Done**.
4. Open **System Settings > Privacy & Security**, scroll down and click **Open Anyway** next to Hivemind. You do this once.

Hivemind opens its window and stays in the menu bar as a hexagon. No Terminal, no Homebrew, no admin password.
To check the download first, run this in Terminal and compare it with [`SHA256SUMS-mac.txt`](https://github.com/Sakib2263/hivemind-app/blob/mac/SHA256SUMS-mac.txt):
`shasum -a 256 ~/Downloads/Hivemind-*.dmg`

## First steps
1. In **Setup**, install the AI tools you want. Tools you already have are found by themselves.
2. In **AI models**, sign in to an account you have, or add a free key. Connected models then show up in Chat.
3. Want to work from Claude, Codex or Antigravity instead? Use **Settings > Connect AI apps**.

## The menu bar icon
| Icon | Meaning |
|---|---|
| Green hexagon | Ready |
| Blue hexagon | Jobs are running |
| Outline | Workers are paused or starting |
| Red triangle | Something needs you: open the menu to see what |

The menu opens the window, pauses or resumes workers, checks for updates, restarts Hivemind, shows the logs and quits.
Quit stops everything, including running jobs.

## Good to know
- **Starts at login.** Turn it off in Settings. The background service starts at login; the icon appears when you open the app.
- **Repairs itself.** If the service or the workers stop, they are started again.
- **Updates itself** when no job or chat is running. You can turn that off. Each download is checked against its published checksum, and if the new version does not start, the old one is put back. An open window reloads by itself.
- **Your files:** settings, keys and usage history are in `~/Library/Application Support/Hivemind`. New projects go to `~/Hivemind`.

## Known limits of this beta
- Claude's 5-hour and weekly limits show "?" on a Mac. Tokens used are still counted.
- Git needs Apple's command line tools, and ffmpeg needs Homebrew. Setup tells you what to do.
- macOS may ask again for access to Documents or Desktop after an update, because the app is not signed yet.

## Uninstall
1. Turn off **Start at login** in Settings, then choose **Quit Hivemind** in the menu bar.
2. Move Hivemind from Applications to the Trash.
3. To remove your settings and history too, delete `~/Library/Application Support/Hivemind`.
