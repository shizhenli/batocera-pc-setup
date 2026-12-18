---
title: "Batocera USB Not Booting: Fix the PC Skipping the Drive and Returning to the Existing OS"
description: "Troubleshoot Batocera USB not booting when the PC skips the drive and returns to the existing OS. Step-by-step checks for boot order, USB integrity, and firmware settings."
seo_title: "Batocera USB Not Booting: Fix PC Skips USB and Returns to Existing OS"
seo_description: "Troubleshoot Batocera USB not booting when the PC skips the drive and returns to the existing OS. Step-by-step checks for boot order, USB integrity, and firmware settings."
keywords:
  - "batocera usb not booting"
date: 2026-12-18T08:59:15+08:00
publishDate: 2026-12-18T08:59:15+08:00
draft: false
categories:
  - "Game Console Boot"
category_slug: "game-console-boot"
---

You inserted the Batocera USB, rebooted, and the PC skipped it and loaded the existing OS instead. This points to a boot-order or firmware issue, not a Batocera problem. Here is a controlled diagnosis.

![A mini PC, controller, and monitor running a Batocera game](/images/service-detail-960.webp "Batocera x86 PC and television test setup")

## Check Boot Order and USB Detection

Enter your PC's boot menu (usually F12, F11, or Esc at power-on). Look for the USB drive by name or as a UEFI/legacy entry. If it is missing, the firmware is not seeing it. If it appears but is not first, select it manually. Result: if the USB is absent from the menu, move to the next check. If present but skipped, set it as first boot device and save.

## Verify the USB Is Bootable

On another computer, open the USB and confirm it contains a boot folder and an EFI folder for UEFI systems. A quick verification test: recreate the USB with the official Batocera image writer, then try booting again. If it still skips, test the USB on a different PC to rule out the drive itself.

## Adjust Firmware Settings

Disable Secure Boot and Fast Boot in your BIOS/UEFI. Enable CSM or Legacy Boot only if your Batocera image is legacy. Set USB boot to enabled. Save and exit. This often resolves **batocera usb not booting** when the firmware ignores removable media.

## Verification Test

With the USB set first and Secure Boot off, reboot. You should see the Batocera boot menu or splash. If the PC still returns to the existing OS, the USB may be faulty or the port may be inactive. Try a rear USB 2.0 port.

## Rollback and Recovery

If changes prevent the PC from booting its existing OS, re-enter firmware and restore default boot order. Keep your original OS drive untouched. For persistent issues, [Ask for help](/#consult).
