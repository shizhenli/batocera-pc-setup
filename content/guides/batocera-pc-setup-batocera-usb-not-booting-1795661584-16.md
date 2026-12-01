---
title: "Batocera USB Not Booting: Diagnose the Boot Order and USB Detection"
description: "Troubleshoot Batocera USB not booting when the PC skips the drive and returns to the existing OS. Check boot order, USB detection, and Secure Boot with clear results."
seo_title: "Batocera USB Not Booting: Fix Boot Order and USB Detection"
seo_description: "Troubleshoot Batocera USB not booting when the PC skips the drive and returns to the existing OS. Check boot order, USB detection, and Secure Boot with clear results."
keywords:
  - "batocera usb not booting"
date: 2026-12-01T10:59:16+08:00
publishDate: 2026-12-01T10:59:16+08:00
draft: false
categories:
  - "Game Console Boot"
category_slug: "game-console-boot"
---

You plug in your Batocera USB, power on the PC with a controller connected, and the machine boots straight into the existing OS instead of Batocera.

## Confirm the PC sees the USB at all

Restart and enter the firmware boot menu (usually F12, F11, or Esc during POST). Look for your USB drive by name or capacity. If it appears, select it once and observe: if Batocera starts, the drive is fine and the boot order is the problem. If it does not appear, move the USB to a rear USB 2.0 port directly on the motherboard, power off fully, and recheck. A drive that never appears here is not being enumerated by firmware.

## Check boot order and Secure Boot

Enter firmware setup and set the USB entry first in the boot priority. Save and exit. If the PC still returns to the existing OS, disable Secure Boot and enable CSM or legacy USB boot if your firmware offers it. Interpretation: if the USB entry is missing from boot priority entirely, firmware is filtering it, which often points to Secure Boot or a GPT/MBR mismatch.

## Verification test

With the USB first in boot order and Secure Boot off, restart. You should see the Batocera boot menu or splash rather than the existing OS. If it still skips, boot the USB on a second machine to separate a drive problem from a firmware problem.

## Rollback and recovery

If changes make the PC unbootable, re-enter firmware setup and restore default boot settings, then set the internal disk first again. Your existing OS remains untouched because these steps only change boot selection.

If the drive is detected but **Batocera USB not booting** persists after these checks,

![A mini PC, controller, and monitor running a Batocera game](/images/service-detail-960.webp "Batocera x86 PC and television test setup")

[Ask for help](/#consult) with your firmware boot menu details.
