# Questions and fixes

**Where did Hivemind go?**
It has a new name: Relvark. It is the same app, and the update keeps your settings, keys, chats and projects. Close and reopen connected AI apps once after the update. On a Mac the app may keep the old name in Applications until the update after this one.

**It says "Open Relvark from its launcher".**
The window lost its sign-in because the app restarted. Open it again from the shortcut.

**Windows says "Windows protected your PC".**
This beta is not code-signed yet. Click **More info**, then **Run anyway**. You can check the file against `SHA256SUMS.txt` on the release page first.

**macOS says it can't check the app.**
This beta is not signed with Apple yet. Click **Done**, then open **System Settings > Privacy & Security** and click **Open Anyway**. See the [Mac guide](MACOS.md).

**The app doesn't open.**
Right-click the Relvark icon in the tray and choose **Restart**. Details are in `%LOCALAPPDATA%\Relvark\logs` (`%LOCALAPPDATA%\Hivemind\logs` if you installed it before the new name). On a Mac, choose **Restart** or **Show logs** in the menu bar icon.

**How do I update or uninstall?**
Relvark updates itself. To do it now: **Save & update** > **Check for updates**. Your settings, keys, chats and projects stay. Uninstall from Windows Settings > Apps > Relvark. On a Mac, see the [Mac guide](MACOS.md).

**Do I need to pay for anything?**
No. Relvark is free for personal use, and one free AI account is enough to start. Paid plans you already have are used too.

**Can I use it at work?**
The licence covers personal and other noncommercial use only. See [LICENSE](../LICENSE).

**Why not use Claude Code, Codex, OpenCode or ZCode directly?**
You can, and Relvark works together with them. It adds the change to another AI at a limit, a test for every job, and one window for all of it. [Side by side](WHY.md).

**I am new. What do I need?**
One AI. Open **AI models** and sign in to one you have, or add one free key. Everything else in Setup is marked "Optional".

**Which file for Linux?**
The AppImage runs everywhere; the .deb is for Ubuntu, Debian and Mint. See the [Linux guide](LINUX.md).

**Save & update fails at the upload step.**
Setup > This PC > **Install basics** installs Git. Then try again.

**A job failed. What now?**
Open it in Jobs to see each try, the check result and why it stopped. Limits and sign-in problems move the job to the next model by itself.

**How do I use it from my phone?**
Settings (top right) > Phone access. Install Tailscale on the PC and the phone with the same account, press Turn on phone access and scan the QR code.
Only the PC can turn sharing on or make a new link. New link signs the old phone out.

**Is my data sent anywhere?**
Not to us: there is no Relvark server. But the AI models you use see the work you give them. A job on a cloud model sends its instructions and the files it needs to that provider, and some free models may use your text for training. For private work, use a local model or a provider you trust. Phone access goes through your private Tailscale network only.

**Still stuck?**
Use "Copy diagnostics" on the error and send it to your assistant.
