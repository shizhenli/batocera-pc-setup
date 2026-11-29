---
title: "Batocera USB Not Booting: Fix the PC Skipping the Drive"
description: "Fix batocera usb not booting when your PC skips the USB drive and returns to the existing OS. Step-by-step checks for boot order, USB detection, and verification."
seo_title: "Batocera USB Not Booting: Fix the PC Skipping the Drive"
seo_description: "Fix batocera usb not booting when your PC skips the USB drive and returns to the existing OS. Step-by-step checks for boot order, USB detection, and verification."
keywords:
  - "batocera usb not booting"
date: 2026-11-29T10:59:19+08:00
publishDate: 2026-11-29T10:59:19+08:00
draft: false
categories:
  - "Game Console Boot"
category_slug: "game-console-boot"
---

You've written Batocera to a USB drive, plugged it in, and your PC boots straight into Windows or Linux instead of Batocera. The symptom is clear: the PC skips the USB or returns to the existing OS, and you're stuck at the **batocera usb not booting** step without a controlled diagnosis. Let's fix that.

## Check the USB Drive Is Detected

Restart and enter your PC's boot menu (often F12, F11, or Esc during startup). Look for the USB drive in the list. If it appears, select it and see if Batocera starts. If it doesn't appear, the drive isn't being seen at boot. Try a different USB port, preferably a rear USB 2.0 port, and avoid hubs. Recheck the boot menu. If it still doesn't show, the drive may not be bootable; reflash Batocera using the official tool and verify the image wrote without errors.

## Confirm Boot Order and Mode

Enter BIOS/UEFI settings and check the boot order. The USB drive should be first, or use the one-time boot menu. Also check whether the system is in UEFI or Legacy mode. Batocera images are typically UEFI; if your PC is set to Legacy only, it may skip the drive. Switch to UEFI or enable CSM if needed. Save and exit. If the PC still returns to the existing OS, the drive is likely not bootable or the port is failing.

## Verification Test

After adjusting, restart and watch for the Batocera splash. If you see it, the fix worked. If the PC still skips the USB, try the drive on another PC to confirm it boots there. That isolates whether the issue is the drive or your PC's boot settings.

## Rollback and Recovery

If changes to BIOS cause problems, note your original settings and restore them. If the USB drive is faulty, reflash it or use a different drive. For persistent issues,

![A mini PC, controller, and monitor running a Batocera game](/images/service-detail-960.webp "Batocera x86 PC and television test setup")

[Ask for help](/#consult).
