---
title: "Batocera USB Not Booting: Fix the PC Skipping the Drive"
description: "Fix batocera usb not booting when your PC skips the USB drive and returns to the existing OS. Step-by-step checks for boot order, USB detection, and verification."
seo_title: "Batocera USB Not Booting: Fix the PC Skipping the Drive"
seo_description: "Fix batocera usb not booting when your PC skips the USB drive and returns to the existing OS. Step-by-step checks for boot order, USB detection, and verification."
keywords:
  - "batocera usb not booting"
date: 2026-11-29T10:59:19+08:00
lastmod: 2026-11-29T21:23:02+08:00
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

Enter BIOS/UEFI settings and check the boot order. Prefer the one-time boot menu so you can test without permanently changing the order. Confirm the mode expected by the exact Batocera image and version: some images boot in UEFI mode, others need Legacy/CSM. Do not assume every Batocera build is UEFI-only. If Secure Boot is enabled, check the Batocera Secure Boot documentation for that version; disable it only when the documented image requires it, and record the setting first. If BitLocker is enabled, save the recovery key and understand the recovery prompt before changing firmware settings. Save and exit. If the PC still returns to the existing OS, test the drive on another PC before concluding that the port or image is faulty.

## Verification Test

After adjusting, restart and watch for the Batocera splash. If you see it, the fix worked. If the PC still skips the USB, try the drive on another PC to confirm it boots there. That isolates whether the issue is the drive or your PC's boot settings.

## Rollback and Recovery

If changes to firmware cause problems, restore the original settings you recorded, including Secure Boot and boot mode. If BitLocker prompts for recovery, use the saved recovery key. If the USB drive is faulty, reflash it or use a different drive. For persistent issues, include the exact Batocera version, image mode (UEFI/Legacy), Secure Boot state, and the PC model in your request.

![A mini PC, controller, and monitor running a Batocera game](/images/service-detail-960.webp "Batocera x86 PC and television test setup")

[Ask for help](/#consult).
