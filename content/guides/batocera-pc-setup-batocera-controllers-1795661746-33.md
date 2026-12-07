---
title: "Batocera Controllers Not Working at the Menu: A Quick Detection Fix"
description: "Batocera boots from USB but your controller sends no input to the menu? Run these focused checks to confirm detection and restore control."
seo_title: "Batocera Controllers Not Working at the Menu: A Quick Detection Fix"
seo_description: "Batocera boots from USB but your controller sends no input to the menu? Run these focused checks to confirm detection and restore control."
keywords:
  - "batocera controllers"
date: 2026-12-07T08:59:18+08:00
publishDate: 2026-12-07T08:59:18+08:00
draft: false
categories:
  - "Game Console Boot"
category_slug: "game-console-boot"
---

## The scenario

You boot Batocera from a USB stick, the menu appears, but your controller does nothing and you are stuck at the controller is not detected step.

## Check the connection path first

Unplug the controller and plug it into a different USB port, preferably a rear port directly on the motherboard rather than a hub or front-panel extension. Reboot and watch the boot messages. If the controller's light stays off, the PC is not seeing it at the hardware level, so try another cable or controller before touching software.

## Confirm what Batocera sees

At the menu, press F4 to open a terminal and run `lsusb`. Look for your controller's vendor name or a generic gamepad entry. If it appears, the device is detected and the problem is mapping. If it does not appear, the issue is physical or port-related. You can also check `dmesg | tail` right after plugging it in; a new input line means the kernel registered it.

## Verification test

Reboot into Batocera and press a button during the splash screen, then again at the menu. If the menu highlight moves, detection is restored. If nothing changes but `lsusb` showed the device, press Start to open the controller configuration and remap.

## Rollback note

If you changed any configuration before this happened, restore your previous backup of the boot partition or reflash the USB image; this returns you to a known-good state without losing your ROMs on a separate drive.

![A mini PC, controller, and monitor running a Batocera game](/images/service-detail-960.webp "Batocera x86 PC and television test setup")

If these steps leave you at the same point, [ask for help](/#consult) with your `lsusb` output and we can narrow down the **batocera controllers** detection issue together.
