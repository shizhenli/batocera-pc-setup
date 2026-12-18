---
title: "USB Boot Controller Not Detected: Diagnose Input Before the Menu"
description: "Fix a controller that is not detected when Batocera boots from USB. Step-by-step checks for USB port, cable, and controller mode, plus a verification test and recovery note."
seo_title: "Batocera USB Boot: Controller Not Detected at Menu"
seo_description: "Fix a controller that is not detected when Batocera boots from USB. Step-by-step checks for USB port, cable, and controller mode, plus a verification test and recovery note."
keywords:
  - "batocera controller not detected"
date: 2026-12-18T10:59:16+08:00
publishDate: 2026-12-18T10:59:16+08:00
draft: false
categories:
  - "Game Console Boot"
category_slug: "game-console-boot"
---

You boot Batocera from a USB stick, the menu appears, but your controller does nothing—no cursor movement, no button presses. This is a common **batocera controller not detected** situation, and it usually comes down to one of three things: the port, the cable, or the controller's mode.

![A mini PC, controller, and monitor running a Batocera game](/images/service-detail-960.webp "Batocera x86 PC and television test setup")

## Check the Physical Connection First

Start by moving the controller to a different USB port on the PC—preferably a rear port directly on the motherboard, not a front-panel hub. If you are using a cable, swap it for a known-good data cable; some cables are charge-only and will never carry input. For wireless controllers, connect them wired first to rule out pairing issues. After each change, wait five seconds and press a button. If the menu responds, you have found the fault.

## Confirm the Controller Mode

Many controllers have a switch or button combination for different modes (e.g., XInput vs. DirectInput). Set it to the mode your Batocera build expects—usually XInput for Xbox-style pads. On PlayStation controllers, ensure they are not stuck in a Bluetooth pairing state; a quick reset with a paperclip in the pinhole often restores wired detection. If the controller has a sync button, hold it until the light behaves differently, then retry.

## Verification Test

Reboot the PC with the controller already plugged in. At the Batocera menu, press the D-pad in each direction and then the A/Cross button. If the highlight moves and a selection registers, input is restored. If nothing happens, try a second known-working controller to determine whether the fault is the PC port or the original controller.

## Rollback and Recovery

If a recent configuration change caused this, boot without the USB stick, then reinsert it and restore your previous batocera.conf from backup. If you cannot regain input, [Ask for help](/#consult) with your PC model and controller type for a targeted diagnosis.
