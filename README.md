<p align="center">
  <img src="mango.png" width="90" alt="Orange mango logo">
</p>
<h1 align="center">Mangos derooter</h1>
<p align="center">
  Review known root installers on Meta Quest and finish removing root with your original manager.
</p>
<p align="center">
  <strong><a href="https://github.com/Mango7909/Mangos-derooter/releases/download/v1.4.0/Mangos-derooter.apk">Download the signed APK · v1.4.0</a></strong>
  &nbsp; · &nbsp;
  <a href="https://github.com/Mango7909/Mangos-derooter/releases/tag/v1.4.0">Release notes and checksum</a>
</p>

## Deroot with superuser access

**v1.4.0 preview** · The new flow has been tested locally with simulated responses and temporary files. It still needs testing on Quest hardware with SukiSU.

1. Install the signed APK on the primary profile and open **Library → Unknown Sources → Mangos derooter**.
2. Choose **Grant superuser → Request access**. Only grant access if you trust this build. Superuser gives the app full control of the headset. If needed, enable Mangos derooter in SukiSU’s **Superuser** list and retry. This ends any Mangos wireless session.
3. Select **Deroot** within two minutes. Without a verified scan, the button gets a red outline and shows **Error — Superuser access required**. No files are removed by the initial scan.
4. Review the installation files and uncheck anything you want to keep. **Remove selected items** permanently deletes the selected matches. Mangos checks access again and rescans afterward.
5. **Finish in your original root manager.** Use its full uninstall option if available and follow its restart instructions. Keep the manager until that step is complete. Mangos cannot undo a modified kernel or boot image.
6. Reopen Mangos and choose **Finish setup**. After completing the manager step, choose **I finished in my manager**, then **Delete Mangos derooter** or **No, keep for next time**. Android handles the uninstall. Revoke superuser access if you keep Mangos and root is still available.

The privileged scan covers recognized installers and selected installation files in `/data/local/tmp` and its hidden `.tiramisu` folder. Only an empty staging folder can be removed. The scan skips unrelated files and service entries. It cannot guarantee complete removal. Do not root an unrooted headset to run this step.

## Wireless debugging

For remaining files and supported app uninstalls, use the primary headset profile, Android 11 or later, and Android’s Wireless debugging settings. Some Quest versions restrict access. This mode does not require superuser.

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
