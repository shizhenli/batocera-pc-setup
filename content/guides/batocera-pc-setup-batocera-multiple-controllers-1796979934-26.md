---
title: "Batocera Multiple Controllers: Fix No Input When Booting from USB"
description: "Batocera boots from USB but no controller input reaches the menu. Diagnose multiple controller detection with step-by-step checks, a verification test, and a safe rollback."
seo_title: "Batocera Multiple Controllers Not Detected: USB Boot Input Fix"
seo_description: "Batocera boots from USB but no controller input reaches the menu. Diagnose multiple controller detection with step-by-step checks, a verification test, and a safe rollback."
keywords:
  - "batocera multiple controllers"
date: 2026-12-19T10:59:16+08:00
publishDate: 2026-12-19T10:59:16+08:00
draft: false
categories:
  - "Game Console Boot"
category_slug: "game-console-boot"
---

You boot Batocera from a USB stick with a controller plugged in, but the menu appears and no button press registers. This is the controller is not detected stage, and you can diagnose it without guessing.

![A mini PC, controller, and monitor running a Batocera game](/images/service-detail-960.webp "Batocera x86 PC and television test setup")

## Check the physical connection first

Unplug the controller, then plug it directly into a rear USB port on the PC, not a hub or front-panel extension. Reboot and watch the first ten seconds. If the controller light stays off, the port or cable is the problem. If the light comes on but the menu still ignores input, move to the next check.

## Confirm Batocera sees the device

At the menu, press F4 to open the terminal. Run `lsusb` and look for your controller's vendor name. If it appears, the hardware is detected and the issue is mapping. If it does not appear, try a different cable and port, then run `lsusb` again. A controller that never appears is an electrical or firmware issue, not a Batocera setting.

## Test one controller before adding others

Disconnect every other controller. Reboot with only the problem controller attached. If input now works, the original failure was caused by **batocera multiple controllers** competing during detection. Reconnect the second controller only after the first is mapped in the menu.

## Verification test

Open the controller mapping screen and press each button when prompted. A working setup shows every prompt advancing. Then return to the main menu and press a direction twice; the highlight must move both times. If it moves once and stops, the mapping is incomplete.

## Rollback and recovery

If changes made things worse, shut down, remove the USB stick, and restore your previous working configuration file from backup. Boot again and confirm the menu responds before making further changes. For a guided diagnosis of your exact hardware, [Ask for help](/#consult).
