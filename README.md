<p align="center">
  <img src="mango.png" width="90" alt="Orange mango logo">
</p>
<h1 align="center">Mangos derooter</h1>
<p align="center">
  Find and remove recognized root apps and installation files on Meta Quest.
</p>
<p align="center">
  <strong><a href="https://github.com/Mango7909/Mangos-derooter/releases/download/v1.8.0/Mangos-derooter.apk">Download the signed APK · v1.8.0</a></strong>
  &nbsp; · &nbsp;
  <a href="https://github.com/Mango7909/Mangos-derooter/releases/tag/v1.8.0">Release notes and checksum</a>
</p>

## Deroot in one review

Open **Library → Unknown Sources → Mangos derooter** on the primary headset profile. Tap **Deroot**. Mangos finds recognized files automatically, including files from supported tools you’ve already removed.

1. **Grant superuser access** in your root manager if prompted. Only grant access if you trust this build. If access is denied, nothing is deleted. If you’ve already unrooted, use **Root is already off** when offered. Never root a headset to run cleanup.
2. **Are you sure you want to deroot?** Review the list. **Yes** permanently deletes the listed files and removes any listed ZakoRoot and Tiramisu installers with their local app data. **No** cancels. The results show remaining matches and skipped items.
3. **Finish removing root** with the original manager’s supported uninstall method. Restart as directed. Removing an app by itself cannot undo a modified kernel or boot image.
4. **Reopen Mangos** after the restart. When no root indicators are visible, Mangos offers to remove the remaining Singularity Magisk, Magisk, SukiSU Nova and SukiSU Ultra apps from your review. Verify that root is off before approving each Android uninstall. Cancelling stops the queue. Already deleted items cannot be restored.

## What the scan covers

- Recognized installers and Zako diagnostic reports in Downloads, at the top level of shared storage and in supported tool folders. This includes hidden subfolders up to six levels deep.
- Known installation scripts, small status files, logs and installer copies in temporary storage and the hidden `.tiramisu` folder. The superuser review supports up to 256 entries. Scan again if a limit was reached.
- When root is off, **Scan remaining files too** can check shared storage. Android 11 or later may ask for **All files access**. This grants broad access to shared storage and can be revoked in Android Settings afterward.

Mangos matches package IDs, filenames and locations. Check your list before confirming. Changed files, links, protected services and unrecognized files may remain. Mangos cannot certify that every trace of root is gone.

## Optional wireless scan after restart

Use **Check temporary files wirelessly** or **Scan temporary folders too** to review recognized inactive service files after root is off. Some Quest builds restrict wireless debugging.

1. On trusted Wi-Fi, open **Developer options → Wireless debugging** in Android Settings.
2. Select **Pair device with pairing code**. In Mangos, enter the pairing port and six-digit code.
3. Select **Connect** using the separate port next to **IP address & port**. Review the scan before pressing **Yes**. End the session and turn off wireless debugging when finished.

Pairing grants debugging access. Mangos connects to the same headset only. Sessions last up to ten minutes.

**Testing** · v1.8.0 was tested locally with simulated responses and disposable files. The new flow has not been tested on a Quest.

This repository contains documentation and signed releases. The Mangos app source stays private. The APK includes third-party notices and the source for its LGPL library.
