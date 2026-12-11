---
title: "Batocera Controllers Not Detected: Diagnose No Input Before the Menu"
description: "Controller not detected in Batocera after USB boot? Follow these practical checks to diagnose no input at the menu and restore controller detection."
seo_title: "Batocera Controllers Not Detected: Diagnose No Input Before the Menu"
seo_description: "Controller not detected in Batocera after USB boot? Follow these practical checks to diagnose no input at the menu and restore controller detection."
keywords:
  - "batocera controllers"
date: 2026-12-11T10:59:16+08:00
publishDate: 2026-12-11T10:59:16+08:00
draft: false
categories:
  - "Game Console Boot"
category_slug: "game-console-boot"
---

You boot Batocera from a USB stick, the menu appears, but your controller does nothing—no cursor movement, no button presses.

## Confirm the controller is seen by the PC

Start by ruling out the physical connection. Unplug the controller, then plug it into a different USB port—preferably one directly on the motherboard, not a hub. If it is wireless, replace the batteries or charge it, and re-pair the dongle. Watch the controller's LED: a steady light usually means it has power, but not necessarily that Batocera has bound it as an input device.

## Check Batocera's input detection

At the main menu, use a keyboard to navigate to Controller & Bluetooth Settings. Look for your controller in the list of detected devices. If it appears but does not respond, the mapping may be incomplete—select it and run the input configuration. If nothing appears, the system is not receiving a usable HID signal from the device.

## Interpret the result

If the controller shows up but no button registers during mapping, the issue is likely a mapping or driver mismatch. If it never appears, suspect the cable, port, or controller mode. Some controllers need to be switched from a proprietary mode to a standard gamepad mode before Batocera will see them.

## Verification test

Return to the main menu and press a direction on the D-pad. The highlight should move. Then open a game and confirm the same input works there.

## Rollback note

If a recent mapping change caused the problem, delete the controller configuration from the settings menu and reboot to restore defaults.

If these steps do not restore input, the issue may need deeper diagnosis of your **batocera controllers** setup.

![A mini PC, controller, and monitor running a Batocera game](/images/service-detail-960.webp "Batocera x86 PC and television test setup")

[Ask for help](/#consult) with your exact controller model and connection type.
