<p align="center">
  <img src="mango.png" width="90" alt="Orange mango logo">
</p>
<h1 align="center">Mangos derooter</h1>
<p align="center">
  Find and remove recognized root apps and installation files on Meta Quest.
</p>
<p align="center">
  <strong><a href="https://github.com/Mango7909/Mangos-derooter/releases/download/v1.10.0/Mangos-derooter.apk">Download the signed APK · v1.10.0</a></strong>
  &nbsp; · &nbsp;
  <a href="https://github.com/Mango7909/Mangos-derooter/releases/tag/v1.10.0">Release notes and checksum</a>
</p>

## Clean and restart

Save your work and open **Library → Unknown Sources → Mangos derooter** on the primary Quest profile.

1. Tap **Deroot** and grant superuser access if prompted. Only grant access if you trust the app.
2. Review the apps and files. **Clean & restart** permanently deletes the listed eligible files, removes listed ZakoRoot and Tiramisu installers with their data, and requests a normal restart. **No** cancels before cleanup. A restart closes running apps. If the restart request fails, restart normally.
3. Tap the optional notification or reopen Mangos after the restart. If checks pass, Android asks before removing each reviewed manager app and its data. Cancelling an Android prompt stops the queue.

Mangos can check Singularity, Singularity Magisk, Magisk, SukiSU Nova and SukiSU Ultra after a restart. It keeps managers available if it detects root, cannot verify the boot state or finds an app change. This flow targets temporary root. It cannot undo permanent boot or kernel changes or certify that every root file is gone.

## How the automatic retry works

Mangos checks recognized RootBeer and Tiramisu files again after installer removal while superuser access is still available. If a service is still busy or its status is unclear, Mangos leaves its files in place.

When the review offers a background retry, **Clean & restart** also approves one attempt after the next reboot using an existing wireless debugging pairing on this headset. This lasts for one restart or 24 hours, whichever comes first. The retry runs even if notifications are off. If Android delays the job, opening Mangos can start the same check.

Only the reviewed, unchanged temporary files qualify. New files, changed files, links and active services are skipped. The background task cannot uninstall apps, request root, pair a device or turn debugging on. If wireless debugging is off, the local port is unavailable, or the pairing no longer works, check the results in Mangos. A separate wireless scan may still be necessary.

## What gets scanned

- Recognized installers and reports in Downloads, shared storage and supported tool folders, including hidden subfolders up to six levels deep.
- Known scripts, small files and temporary installation files, including the hidden `.tiramisu` folder. Up to 256 immediate entries can appear in one superuser review.

Review the list before confirming. If Android requests **All files access** for shared storage, you can revoke it afterward.

## Optional wireless pairing

Choose **Connect wireless debugging** in the review to set up automatic retry, or **Check remaining files wirelessly** for a separate scan. When upgrading from an earlier version, you may need to reconnect once. Some Quest builds limit wireless debugging.

1. On trusted Wi-Fi, open **Developer options → Wireless debugging** in Android Settings.
2. If this headset has not been paired, select **Pair device with pairing code**. Enter the pairing port and six-digit code in Mangos.
3. Use the separate port next to **IP address & port** to connect. Pairing grants debugging access. Turn wireless debugging off when finished.

**Testing** · v1.10.0 passed 398 local checks using temporary files and simulated responses. The reboot, wireless retry and uninstall prompts have not been verified on a Quest.

This repository contains documentation and signed releases. The Mangos app source stays private. The APK includes third-party notices and the source for its LGPL library.
