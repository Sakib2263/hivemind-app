# Questions and fixes

**It says "Open Hivemind Control from its launcher".**
The window lost its sign-in because the app restarted. Open it again from the shortcut.

**Windows says "Windows protected your PC".**
This beta is not code-signed yet. Click **More info**, then **Run anyway**. You can check the file against `SHA256SUMS.txt` on the release page first.

**macOS says it can't check Hivemind.**
This beta is not signed with Apple yet. Click **Done**, then open **System Settings > Privacy & Security** and click **Open Anyway**. See the [Mac guide](MACOS.md).

**The app doesn't open.**
Right-click the Hivemind icon in the tray and choose **Restart**. Details are in `%LOCALAPPDATA%\Hivemind\logs`. On a Mac, choose **Restart** or **Show logs** in the menu bar icon.

**How do I update or uninstall?**
Run the newer setup file from the releases page; your settings, keys and projects stay. Uninstall from Windows Settings > Apps > Hivemind Control. On a Mac, see the [Mac guide](MACOS.md).

**Save & update fails at the upload step.**
Setup > This PC > **Install basics** installs Git. Then try again.

**A job failed. What now?**
Open it in Jobs to see each try, the check result and why it stopped. Limits and sign-in problems move the job to the next model by itself.

**How do I use it from my phone?**
Settings (top right) > Phone access. Install Tailscale on the PC and the phone with the same account, press Turn on phone access and scan the QR code.
Only the PC can turn sharing on or make a new link. New link signs the old phone out.

**Is my data sent anywhere?**
No. The app runs on your computer. Phone access goes through your private Tailscale network only.

**Still stuck?**
Use "Copy diagnostics" on the error and send it to your assistant.
