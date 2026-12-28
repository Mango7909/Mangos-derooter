<p align="center">
  <img src="mango.png" width="90" alt="Orange mango logo">
</p>
<h1 align="center">Mangos derooter</h1>
<p align="center">
  Find and remove recognized root apps and installation files on Meta Quest.
</p>
<p align="center">
  <strong><a href="https://github.com/Mango7909/Mangos-derooter/releases/download/v1.7.0/Mangos-derooter.apk">Download the signed APK · v1.7.0</a></strong>
  &nbsp; · &nbsp;
  <a href="https://github.com/Mango7909/Mangos-derooter/releases/tag/v1.7.0">Release notes and checksum</a>
</p>

## Automatic cleanup

**Deroot → review the matches → Yes.** Mangos finds supported files automatically. No file picker or checkboxes.

1. Install the APK on the primary headset profile and open **Library → Unknown Sources → Mangos derooter**.
2. Tap **Deroot**. On first use, choose **Open file access settings**. Enable **All files access** for Mangos derooter and return to the app. Android 11 or later is required for automatic scans.
3. Read the list. Confirm that root is off before uninstalling your manager. **Yes** permanently deletes the listed files and asks Android to uninstall the listed apps and their local data. **No** cancels before deletion.
4. Review the results. Android may ask for confirmation for each app. Cancelling an uninstall stops further app removals. Already deleted files cannot be recovered.

**Permission scope** · All files access gives broad read and write access to shared storage. Only grant it if you trust the build. You can revoke it in Android Settings after cleanup.

## What Mangos checks

- Supported root apps on the primary profile, including SukiSU Nova, ZakoRoot, Tiramisu, KernelSU, Magisk and APatch.
- Recognized installer filenames and Zako diagnostic reports in Downloads, the top level of shared storage and known root-tool folders. Folder searches go up to six levels deep.
- With wireless debugging, known temporary files and the hidden .tiramisu staging folder, including small files and empty staging folders.

Matches are based on package IDs, names and locations. Mangos skips links, changed files and ambiguous matches. A partial scan or a clear result cannot certify that the headset is unrooted.

## Optional wireless scan

Select **Use wireless debugging instead** or **Scan temporary folders too**. On trusted Wi-Fi, open **Developer options → Wireless debugging** in Android Settings. Some Quest builds restrict access.

1. Select **Pair device with pairing code**. In Mangos, enter the pairing port and six-digit code.
2. Select **Connect** using the separate port next to **IP address & port** on the main Wireless debugging page.
3. Review the automatic scan before pressing **Yes**. End the session and turn off wireless debugging when finished.

Pairing grants debugging access. Mangos connects to the same headset only. Sessions last up to ten minutes.

## If root is still active

Keep your original manager until you have finished removing root. Use its supported uninstall option if available. The separate ZakoRoot and Tiramisu installer review requests superuser access before showing its removal list. Do not root a headset just to run cleanup.

Restart as directed, then open **Deroot** again. Mangos cannot restore a modified kernel or boot image or guarantee that every root-related file is gone.

**Testing** · v1.7.0 was tested locally with simulated responses and disposable files. The new flow has not been tested on a Quest.

This repository contains documentation and signed releases. The Mangos app source stays private. The APK includes third-party notices and the source for its LGPL library.
