---
title: "Batocera Controller Not Detected: Diagnose USB Input Before the Menu"
description: "Fix Batocera when the controller is not detected at the menu. Step-by-step checks for USB input, port, cable, and controller mode."
seo_title: "Batocera Controller Not Detected: Diagnose USB Input Before the Menu"
seo_description: "Fix Batocera when the controller is not detected at the menu. Step-by-step checks for USB input, port, cable, and controller mode."
keywords:
  - "batocera controllers"
date: 2026-12-02T10:59:15+08:00
publishDate: 2026-12-02T10:59:15+08:00
draft: false
categories:
  - "Game Console Boot"
category_slug: "game-console-boot"
---

You boot Batocera from a USB stick, see the menu, but your controller does nothing. This guide isolates the input failure before you change any settings.

## Check the physical connection first

Unplug the controller and try a different USB port, preferably a rear port directly on the motherboard. Avoid hubs and front-panel extensions during diagnosis. Reboot and watch the controller's LED. If it never lights, the controller is not receiving power. If it lights but input still fails, the problem is data, not power. Swap the cable if it is detachable; a charge-only cable will power the controller but never send input.

## Confirm the controller mode

Many controllers default to a mode Batocera does not read at boot. Put the controller into its standard gamepad mode (often XInput) before powering on the PC. On PlayStation-style pads, hold the home button until the light bar settles. Then reboot. If the menu responds, the mode was the cause.

## Test input at the hardware level

Boot a live Linux desktop from another USB, or use another PC, and open a gamepad tester. Press every button and move each stick. If no input registers there, the fault is the controller or cable, not Batocera. If input works elsewhere, return to Batocera and check that **batocera controllers** are recognized in the controller configuration screen before the menu loads.

## Verification test

Reboot Batocera with only that controller connected. At the menu, press the d-pad and confirm the highlight moves. Then press the confirm button. If both work, input is restored.

## Rollback note

If you changed controller settings in a config file, restore the previous backup before rebooting. If the controller still fails after these checks,

![A mini PC, controller, and monitor running a Batocera game](/images/service-detail-960.webp "Batocera x86 PC and television test setup")

[Ask for help](/#consult) with your controller model and port type.
