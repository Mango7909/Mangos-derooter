<p align="center">
  <img src="mango.png" width="90" alt="Orange mango logo">
</p>
<h1 align="center">Mangos derooter</h1>
<p align="center">
  Review and remove known root apps and files on Meta Quest. Pair directly on the headset.
</p>
<p align="center">
  <strong><a href="https://github.com/Mango7909/Mangos-derooter/releases/download/v1.3.0/Mangos-derooter.apk">Download the signed APK · v1.3.0</a></strong>
  &nbsp; · &nbsp;
  <a href="https://github.com/Mango7909/Mangos-derooter/releases/tag/v1.3.0">Release notes and checksum</a>
</p>

## Wireless debugging

**v1.3.0 preview** · The wireless flow passed local checks and still needs testing on Quest hardware. It requires the primary headset profile, Android 11 or later, and access to Android’s Wireless debugging settings. Some Quest versions restrict access.

1. Sideload **Mangos-derooter.apk** and open **Library → Unknown Sources → Mangos derooter**.
2. Select **Wireless debugging** (or **Pair** on a small window). On trusted Wi-Fi, open **Developer options → Wireless debugging** and turn it on. If the shortcut is blocked, try opening Android Settings manually.
3. Select **Pair device with pairing code**. Keep that window open. In Mangos, choose **Enter pairing code**, enter the **pairing port** and six-digit code from the popup, then select **Pair**.
4. Go back to the main Wireless debugging screen. Enter the **connection port** shown after the colon in **IP address & port** and select **Connect**. Already paired? Use **Enter connection port** to skip pairing.
5. Review **Root apps**, **Temporary files** and **Downloads**. Confirm only the apps or files you want to remove. Deletion is permanent.
6. Select **Connected → End session** and switch off Wireless debugging in Android Settings. To revoke the pairing, select Mangos under **Paired devices** and choose **Forget**.

## What gets removed

Mangos checks a fixed list of root apps and recognized files. It asks before uninstalling an app or deleting files. Without pairing, you can still open Android’s uninstall prompt for supported apps and choose installers in Downloads.

If cleanup reports a running root tool, turn off root in its manager and follow its restart instructions before scanning again. Mangos cannot restore a modified boot image or kernel. A clear scan does not prove that a headset is unrooted.

Pairing grants debugging access on this headset. Mangos connects only to the same device. Sessions last up to ten minutes. No computer is required for cleanup.

This repository hosts documentation and signed releases. The Mangos app source is private. The APK includes third-party notices and the source for the bundled LGPL library.
