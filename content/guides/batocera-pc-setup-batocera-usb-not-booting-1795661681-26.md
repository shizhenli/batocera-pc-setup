---
title: "Batocera USB Not Booting: Check the Boot Order and USB Mode"
description: "If your PC skips the Batocera USB and returns to the existing OS, check boot order, USB mode, and Secure Boot. A practical troubleshooting guide."
seo_title: "Batocera USB Not Booting: Fix Boot Order and USB Mode"
seo_description: "If your PC skips the Batocera USB and returns to the existing OS, check boot order, USB mode, and Secure Boot. A practical troubleshooting guide."
keywords:
  - "batocera usb not booting"
date: 2026-12-05T08:59:17+08:00
publishDate: 2026-12-05T08:59:17+08:00
draft: false
categories:
  - "Game Console Boot"
category_slug: "game-console-boot"
---

You plug in your Batocera USB, restart the PC, and it boots straight into Windows or your existing Linux install, never showing the Batocera menu. This is a boot-order or firmware handoff problem, not a corrupted image, so start with the firmware settings.

![A mini PC, controller, and monitor running a Batocera game](/images/service-detail-960.webp "Batocera x86 PC and television test setup")

## Check the boot order and one-time boot menu

Restart and press the key your PC uses for the boot menu (often F12, F11, Esc, or F8). If the USB appears there, select it. If it boots, the USB is fine and the default order is wrong. If the USB is missing from the list, go into the firmware setup (usually Del or F2) and look under Boot. Confirm the USB is listed and move it above the internal drive. Save and exit. If the drive still does not appear, try a rear USB 2.0 port and re-seat the stick.

## Check USB mode and Secure Boot

In firmware setup, find USB configuration or legacy support. Enable legacy USB or USB boot if it is disabled. Then check Secure Boot: if it is on, set it to off or other OS, because many Batocera images are not signed for Secure Boot. Save, exit, and boot again. If the PC still skips the drive, the stick may be formatted for UEFI only while the PC is in legacy mode, or the reverse.

## Verification test

With the USB selected in the one-time boot menu, you should see the Batocera splash and then the controller-driven menu. If you land back in the old OS, the firmware is not handing off to the stick. This confirms **batocera usb not booting** is a firmware or port issue rather than a bad image.

## Rollback and recovery

Before changing more settings, note your original boot order and Secure Boot state so you can restore them. If a change makes the PC unbootable, re-enter firmware setup and revert those two values. For guided help, [ask for help](/#consult).
