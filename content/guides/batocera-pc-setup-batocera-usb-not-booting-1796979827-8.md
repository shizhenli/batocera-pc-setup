---
title: "Batocera USB Not Booting: Diagnose Why Your PC Skips the Drive"
description: "PC skips your Batocera USB and returns to the existing OS? Follow these checks to diagnose boot order, USB detection, and firmware settings before reinstalling."
seo_title: "Batocera USB Not Booting: Diagnose Why Your PC Skips the Drive"
seo_description: "PC skips your Batocera USB and returns to the existing OS? Follow these checks to diagnose boot order, USB detection, and firmware settings before reinstalling."
keywords:
  - "batocera usb not booting"
date: 2026-12-14T08:59:17+08:00
publishDate: 2026-12-14T08:59:17+08:00
draft: false
categories:
  - "Game Console Boot"
category_slug: "game-console-boot"
---

You plug in your Batocera USB, power on the PC with a controller connected, and the system boots straight into Windows or Linux instead—so you are stuck at the **batocera usb not booting** stage without a clear diagnosis.

![A mini PC, controller, and monitor running a Batocera game](/images/service-detail-960.webp "Batocera x86 PC and television test setup")

## Check the boot menu first

Restart and press the boot-menu key for your PC (often F12, F11, or Esc). Look for your USB drive by name. If it appears, select it. If the screen flashes and returns to the existing OS, the firmware found the drive but rejected it as bootable. If the drive is absent, skip to the next section.

## Confirm the USB is detected

Enter the firmware setup (usually Del or F2) and open the boot or storage section. Does the USB appear in the device list? If not, try another port—preferably a rear USB 2.0 port—and recheck. A drive that never appears is usually a bad flash or a loose connection, not a Batocera problem.

## Verify boot mode and order

In firmware setup, check whether the PC is set to UEFI or Legacy/CSM. Batocera images are typically written for UEFI. If your PC is in Legacy mode, switch to UEFI, save, and retry. Also confirm the USB is above the internal disk in the boot order.

## Run a verification test

With the USB selected, watch the screen. A brief manufacturer logo followed by the Batocera splash means the bootloader is working. An immediate return to the old OS means the firmware is still choosing the internal disk—recheck boot order. No change at all points to a faulty flash.

## Rollback and recovery

If these checks fail, reflash the USB using the official image writer and verify the download checksum. Keep your existing OS intact until Batocera boots reliably. For guided diagnosis, [Ask for help](/#consult).
