# Relvark on a Mac

**Works on:** Macs with Apple Silicon (M1 or newer), macOS 13 or newer. An Intel version is not available yet.

## Install
1. Download **`Relvark-<version>-arm64.dmg`** from the [Mac release](../../../releases/tag/mac-v2026.12.23.6).
2. Open it and drag **Relvark** onto **Applications**.
3. Open Relvark from Applications. macOS says it can't check the app, because this beta is not signed with Apple yet. Click **Done**.
4. Open **System Settings > Privacy & Security**, scroll down and click **Open Anyway** next to Relvark. You do this once.

Relvark opens its window and stays in the menu bar as a hexagon. No Terminal, no Homebrew, no admin password.
To check the download first, run this in Terminal and compare it with `SHA256SUMS-mac.txt` on the release page:
`shasum -a 256 ~/Downloads/Relvark-*.dmg`

## Coming from Hivemind?
Relvark is the same app with a new name.
- **Easiest:** use the update inside Hivemind. It takes a few seconds. Chats, keys, settings and "Start at login" stay.
- The app may still be called Hivemind in your Applications folder until the update after this one. That is normal.
- **By hand:** choose **Quit** in Hivemind's menu bar icon, install Relvark, open it, then delete Hivemind.
- Your data stays in the old folders, `~/Library/Application Support/Hivemind` and `~/Hivemind`. Relvark uses them.
- Claude, Codex and other connected AI apps: close and open them once.

## First steps
1. In **Setup**, install the AI tools you want. Tools you already have are found by themselves.
2. In **AI models**, sign in to an account you have, or add a free key. Connected models then show up in Chat.
3. New to Relvark? See [your first 10 minutes](GETTING-STARTED.md).
4. Want to work from Claude, Codex or Antigravity instead? Use **Settings > Connect AI apps**.

## The menu bar icon
<p align="center"><img alt="Green hexagon: ready. Blue: jobs are running. Outline: paused or starting. Red triangle: needs you, open the menu to see what" src="../assets/mac-menu-bar.svg" width="900"></p>

The menu opens the window, pauses or resumes workers, checks for updates, restarts Relvark, shows the logs and quits.
Quit stops everything, including running jobs.

## Good to know
- **Starts at login.** Turn it off in Settings. The background service starts at login; the icon appears when you open the app.
- **Repairs itself.** If the service or the workers stop, they are started again.
- **Updates itself** when no job or chat is running. You can turn that off. Each download is checked against its published checksum, and if the new version does not start, the old one is put back. An open window reloads by itself.
- **Your files:** settings, keys and usage history are in `~/Library/Application Support/Relvark`. New projects go to `~/Relvark`. If you had Hivemind before, both folders keep the name Hivemind.

<p align="center"><img alt="How an update works: download, checksum, swap, start check; if it does not start, the old version is put back" src="../assets/mac-updates.svg" width="900"></p>

## Known limits of this beta
- Claude's 5-hour and weekly limits show "?" on a Mac. Tokens used are still counted.
- Git needs Apple's command line tools, and ffmpeg needs Homebrew. Setup tells you what to do.
- macOS may ask again for access to Documents or Desktop after an update, because the app is not signed yet.

## Uninstall
1. Turn off **Start at login** in Settings, then choose **Quit Relvark** in the menu bar.
2. Move Relvark from Applications to the Trash.
3. To remove your settings and history too, delete `~/Library/Application Support/Relvark` (or `Hivemind`, if you had it before).
