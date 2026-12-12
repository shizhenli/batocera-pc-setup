---
title: "Batocera USB Not Booting: Confirm the USB Is Actually Bootable"
description: "Fix Batocera USB not booting when the PC skips the drive or returns to the existing OS. Check the USB, boot entry, and firmware mode before changing settings."
seo_title: "Batocera USB Not Booting: Verify the Drive Before You Change BIOS"
seo_description: "Fix Batocera USB not booting when the PC skips the drive or returns to the existing OS. Check the USB, boot entry, and firmware mode before changing settings."
keywords:
  - "batocera usb not booting"
date: 2026-12-12T08:59:15+08:00
publishDate: 2026-12-12T08:59:15+08:00
draft: false
categories:
  - "Game Console Boot"
category_slug: "game-console-boot"
---

You plug in your Batocera USB, press the boot menu key, and the PC either ignores the drive or boots straight back into the existing OS, so you cannot tell whether the stick is broken or the firmware is skipping it.

![A mini PC, controller, and monitor running a Batocera game](/images/service-detail-960.webp "Batocera x86 PC and television test setup")

## Check the USB Is Seen as a Bootable Device

Power off, insert the USB, then power on and open the one-time boot menu (often F12, F11, or Esc). Look for the drive by name or as a UEFI/legacy entry. If it is absent, the firmware is not reading it as bootable. If it appears but selecting it returns to the existing OS, the boot entry is being rejected. Move the USB to a rear port and repeat once.

## Confirm the Image and Partition Layout

On another computer, open the USB in a partition tool. A working Batocera image shows a small boot partition and a larger data partition. If you see one empty or unformatted partition, the write failed. Re-flash the image with a proper image writer rather than copying files, then repeat the boot-menu check.

## Match Firmware Mode to the Image

Enter firmware settings and note whether the USB entry is UEFI or legacy. If the image was written for UEFI, enable UEFI boot and disable legacy/CSM for that entry; if it was written for legacy, do the reverse. Save, reboot, and open the boot menu again. This is the most common cause of **batocera usb not booting** when the drive is otherwise healthy.

## Verification Test

With the correct mode set, select the USB entry and watch for the Batocera splash rather than the existing OS. If it still returns to the OS, the boot entry is not being accepted; if it reaches the menu, the fix is confirmed.

## Rollback Note

If changes make the PC unbootable, re-enter firmware settings and restore the previous boot order and CSM/UEFI settings. Keep the original OS drive connected until Batocera boots reliably. For a guided check, [ask for help](/#consult).
