---
title: "Batocera USB Not Booting? Diagnose the Skip Before You Reflash"
description: "PC skips your Batocera USB and returns to the existing OS? Follow these checks to confirm boot order, boot mode, and drive integrity before reflashing."
seo_title: "Batocera USB Not Booting: Diagnose the Skip Before Reflashing"
seo_description: "PC skips your Batocera USB and returns to the existing OS? Follow these checks to confirm boot order, boot mode, and drive integrity before reflashing."
keywords:
  - "batocera usb not booting"
date: 2026-12-09T08:59:15+08:00
publishDate: 2026-12-09T08:59:15+08:00
draft: false
categories:
  - "Game Console Boot"
category_slug: "game-console-boot"
---

You plug in your Batocera USB, press the power button, and the PC boots straight into its existing OS as if the drive were invisible.

## Confirm the USB is seen at the firmware level

Reboot and tap the boot-menu key (often F12, F11, or Esc) at the manufacturer splash. Look for the USB entry. If it appears, the drive is detected and the problem is boot order or boot mode. If it does not appear, power off, move the stick to a rear USB 2.0 port, and retry. A missing entry points to the drive or port, not Batocera.

## Check boot order and boot mode

Enter BIOS/UEFI setup and set the USB first in the boot priority. Then verify the boot mode: a UEFI-only install will not appear under Legacy/CSM, and a Legacy install will not appear under UEFI. Switch to match how the image was written, save, and exit.

## Verify the drive itself

On another computer, open the USB and confirm the boot files are present at the root. If the partition table looks empty or the stick mounts read-only, rewrite the image with a fresh download and a known-good writer. This is the most common cause of **batocera usb not booting** when the firmware never lists the drive.

## Verification test

Reconnect the USB, open the boot menu, select the USB entry, and confirm Batocera reaches its menu with controller input working. If the PC still returns to the existing OS, note whether the USB entry was present or absent, as that determines the next step.

## Rollback note

Before changing BIOS settings, record the original boot order and boot mode. If the PC fails to start its normal OS afterward, restore those values and remove the USB.

![A mini PC, controller, and monitor running a Batocera game](/images/service-detail-960.webp "Batocera x86 PC and television test setup")

If the drive is detected but never boots, [ask for help](/#consult) with your boot-menu result.
