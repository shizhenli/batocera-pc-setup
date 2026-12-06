---
title: "Batocera USB Not Booting: Diagnose the Skip and Return to OS"
description: "Troubleshoot batocera usb not booting when your PC skips the USB or returns to the existing OS. Step-by-step checks for boot order, USB integrity, and firmware settings."
seo_title: "Batocera USB Not Booting: Fix PC Skipping USB and Returning to OS"
seo_description: "Troubleshoot batocera usb not booting when your PC skips the USB or returns to the existing OS. Step-by-step checks for boot order, USB integrity, and firmware settings."
keywords:
  - "batocera usb not booting"
date: 2026-12-06T08:59:17+08:00
publishDate: 2026-12-06T08:59:17+08:00
draft: false
categories:
  - "Game Console Boot"
category_slug: "game-console-boot"
---

You've written Batocera to a USB drive, plugged it into your PC, and expected the boot menu—but the computer skips the USB entirely or drops back to your existing OS. This is a boot-order or drive-integrity issue, not a Batocera software fault, and you can diagnose it without reinstalling anything yet.

![A mini PC, controller, and monitor running a Batocera game](/images/service-detail-960.webp "Batocera x86 PC and television test setup")

## Check the boot order and one-time boot menu

Restart and press the manufacturer's boot-menu key (often F12, F11, Esc, or F8) as soon as the logo appears. Look for your USB drive by name or capacity. If it appears, select it and observe: a successful handoff shows the Batocera splash or boot menu. If the drive is absent, the firmware isn't seeing it as bootable—move to the next check. If it appears but returns to the OS, secure boot or legacy/UEFI mismatch is likely.

## Verify the USB is bootable and intact

On another computer, open the drive and confirm it contains an EFI folder (for UEFI) or a boot flag (for legacy). Re-flash the image with balenaEtcher or Raspberry Pi Imager if the structure looks incomplete. Then test the drive on a different PC: if it boots there, your original PC's firmware settings are the culprit; if it fails everywhere, the USB write is faulty.

## Adjust firmware settings

Enter BIOS/UEFI setup and check two things: disable Secure Boot, and match the boot mode to your image (UEFI for modern images, legacy/CSM only if required). Save and retry the one-time boot menu.

## Verification test

With the USB selected, you should reach the Batocera controller-configuration screen within 30 seconds. If you land back in the existing OS, the firmware is still bypassing the drive.

## Rollback note

If changes make the PC unbootable, re-enter BIOS and restore default settings or re-enable Secure Boot to return to your original OS. For a guided diagnosis of **batocera usb not booting**, [ask for help](/#consult).
