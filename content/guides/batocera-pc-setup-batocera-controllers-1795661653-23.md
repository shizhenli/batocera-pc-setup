---
title: "Batocera Controllers: Fix No Input at the Menu When Booting from USB"
description: "Controller not detected after booting Batocera from USB? Follow these steps to diagnose and restore input at the menu."
seo_title: "Batocera Controllers Not Detected: Fix No Input at the Menu (USB Boot)"
seo_description: "Controller not detected after booting Batocera from USB? Follow these steps to diagnose and restore input at the menu."
keywords:
  - "batocera controllers"
date: 2026-12-04T08:59:17+08:00
publishDate: 2026-12-04T08:59:17+08:00
draft: false
categories:
  - "Game Console Boot"
category_slug: "game-console-boot"
---

You boot Batocera from a USB stick, the menu appears, but your controller does nothing—no cursor movement, no button response.

## Check the physical connection first

Unplug the controller and plug it into a different USB port, preferably one directly on the motherboard (rear ports on a desktop). Avoid hubs and front-panel extensions during diagnosis. If the controller has a mode switch (XInput/DInput), set it to XInput. Then reboot Batocera and watch the boot messages: if you see a brief flash of the controller name during startup, the kernel sees it; if not, the issue is below Batocera.

## Confirm whether Batocera sees any input device

At the main menu, press F4 to open a terminal. Type `lsusb` and press Enter. Look for your controller's vendor name or a generic gamepad entry. If it appears, the hardware is recognized but the input mapping may be failing. If it does not appear, try another cable or controller—some cables are charge-only.

## Test with a known-good device

Connect a different controller or a keyboard. If the keyboard navigates the menu but the controller does not, the problem is specific to that controller or its configuration. If nothing works, the USB port or boot medium may be the issue.

## Rollback and recovery

If you recently changed controller settings, boot with the USB stick and select the previous configuration snapshot from the boot menu, or rename the config file via terminal to force defaults. This restores input so you can reconfigure **batocera controllers** without a full reinstall.

## Verification

After any change, reboot and press a button on the controller at the menu. The cursor should move immediately. If it still does not, the controller may be incompatible with the current Batocera build.

![A mini PC, controller, and monitor running a Batocera game](/images/service-detail-960.webp "Batocera x86 PC and television test setup")

[Ask for help](/#consult) with your `lsusb` output and controller model for a targeted diagnosis.
