---
title: "Batocera Multiple Controllers: No Input at the Menu When Using USB Boot"
description: "Troubleshoot Batocera multiple controllers not detected at the menu when booting from USB. Step-by-step checks for input, ports, and configuration to restore controller detection."
seo_title: "Batocera Multiple Controllers: No Input at the Menu When Using USB Boot"
seo_description: "Troubleshoot Batocera multiple controllers not detected at the menu when booting from USB. Step-by-step checks for input, ports, and configuration to restore controller detection."
keywords:
  - "batocera multiple controllers"
date: 2026-12-04T10:59:16+08:00
publishDate: 2026-12-04T10:59:16+08:00
draft: false
categories:
  - "Game Console Boot"
category_slug: "game-console-boot"
---

You boot Batocera from a USB stick with a controller connected, but the menu appears and no button presses register, leaving you stuck before you can even start a diagnosis.

![A mini PC, controller, and monitor running a Batocera game](/images/service-detail-960.webp "Batocera x86 PC and television test setup")

## Check physical connections and controller mode
First, confirm the controller is fully seated in a working USB port. Try a different port, preferably one directly on the motherboard rather than a hub. If your controller has a mode switch (e.g., XInput vs. DirectInput), toggle it and reboot. On the Batocera menu, watch for any LED activity on the controller: if it lights up but still no input, the issue is likely software; if it stays dark, power or cable is suspect.

## Verify Batocera sees the device
Boot again and, at the very first menu, press a key on a keyboard to see if keyboard input works. If the keyboard works but the controller does not, the problem is isolated to controller detection. Next, check if the controller appears in the system's input list by pressing F1 (or your keyboard's equivalent) to open the file manager, then navigate to /var/log/ and open the latest log file. Search for your controller's name or "joystick". If it is absent, Batocera is not enumerating the device.

## Test with a single controller
Disconnect all other controllers and try booting with just one. This helps rule out conflicts when using **batocera multiple controllers**. If the single controller now works, the issue may be port order or power draw from multiple devices.

## Verification test
After any change, reboot and at the menu press a button on the controller. If the selection highlight moves, input is restored. If not, repeat the port and mode checks.

## Rollback and recovery
If a recent configuration change caused the problem, restore your previous batocera.conf from a backup. If you cannot access the menu, mount the USB stick on another computer and revert the last edit. For persistent issues, [ask for help](/#consult) with your log details.
