<p align="center">
  <img src="mango.png" width="90" alt="Orange mango logo">
</p>
<h1 align="center">Mangos derooter</h1>
<p align="center">
  Find and remove recognized root apps and installation files on Meta Quest.
</p>
<p align="center">
  <strong><a href="https://github.com/Mango7909/Mangos-derooter/releases/download/v1.9.0/Mangos-derooter.apk">Download the signed APK · v1.9.0</a></strong>
  &nbsp; · &nbsp;
  <a href="https://github.com/Mango7909/Mangos-derooter/releases/tag/v1.9.0">Release notes and checksum</a>
</p>

## Temporary root cleanup

Use the primary Quest profile. Open **Library → Unknown Sources → Mangos derooter**.

1. Tap **Deroot**. Approve superuser access if prompted. Only grant it if you trust the build.
2. Review the matches and tap **Yes**. Mangos permanently deletes listed files and removes listed ZakoRoot and Tiramisu installers with their data. **No** cancels before cleanup.
3. Save your work. Tap **Restart now** to request a normal restart. A restart closes running apps and can end temporary root. Choose **Later** to delay it. If the restart request is unavailable, restart the headset normally.
4. Tap the optional restart notification or reopen Mangos. Mangos checks the boot state and looks for active root tools. Approve Android’s prompts to uninstall the reviewed manager apps and their data. Cancel any prompt to stop the queue.

The restart step supports Singularity, Singularity Magisk, Magisk, SukiSU Nova and SukiSU Ultra. Mangos checks each app again before asking Android to remove it. The review expires after 24 hours or a second restart. The notification only opens Mangos. No apps or files are deleted in the background at boot.

**If removal pauses** · Mangos keeps managers available when it detects root, cannot verify a locked boot or finds an app change. It cannot undo permanent firmware changes or guarantee that every root file is gone. Do not root a headset to run cleanup.

## What gets scanned

- Known installers and reports in Downloads, shared storage and supported tool folders, including hidden subfolders up to six levels deep.
- Known scripts, small files and installation artifacts in temporary storage and the hidden `.tiramisu` folder. Up to 256 entries can appear in one superuser review.
- RootBeer and Tiramisu service files. Mangos checks the two groups separately. It skips active or uncertain groups. Unknown files, links and protected service entries stay in place.

Matching uses package IDs, filenames and locations. Review the list before confirming. If Android requests **All files access** for a shared storage scan, you can revoke it in Settings afterward.

## Optional wireless scan after restart

If protected temporary files were skipped, use **Check remaining files wirelessly** or **Scan temporary folders too** after root is off. Some Quest builds restrict wireless debugging.

1. On trusted Wi-Fi, open **Developer options → Wireless debugging** in Android Settings.
2. Select **Pair device with pairing code**. In Mangos, enter the pairing port and six-digit code.
3. Select **Connect** using the separate port next to **IP address & port**. Review the scan before pressing **Yes**. End the session and turn off wireless debugging when finished.

Pairing grants debugging access. Mangos connects to the same headset only. Sessions last up to ten minutes.

**Testing** · v1.9.0 was tested locally with simulated responses and disposable files. The restart, notification and uninstall flow has not been verified on a Quest.

This repository contains documentation and signed releases. The Mangos app source stays private. The APK includes third-party notices and the source for its LGPL library.
