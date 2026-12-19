---
title: "Batocera Controllers Not Detected on USB Boot: Diagnose Input Before the Menu"
description: "Fix Batocera controllers not detected when booting from USB: check power, USB port, and input mode, then verify with a keyboard test and recover safely."
seo_title: "Batocera Controllers Not Detected on USB Boot: Diagnose Input Before the Menu"
seo_description: "Fix Batocera controllers not detected when booting from USB: check power, USB port, and input mode, then verify with a keyboard test and recover safely."
keywords:
  - "batocera controllers"
date: 2026-12-19T08:59:18+08:00
publishDate: 2026-12-19T08:59:18+08:00
draft: false
categories:
  - "Game Console Boot"
category_slug: "game-console-boot"
---

You boot Batocera from a USB stick, the menu appears, but your controller does nothing—no cursor movement, no button presses.

![A mini PC, controller, and monitor running a Batocera game](/images/service-detail-960.webp "Batocera x86 PC and television test setup")

## Check power and connection first

Confirm the controller is charged or wired. For wireless pads, replace batteries or charge fully; a weak battery can pair but not send input. Plug the controller directly into a rear USB port on the PC, not a hub or front-panel port. Rear ports often have better power delivery and fewer enumeration issues.

## Interpret the detection result

Watch the screen as Batocera starts. If you see a brief controller name or LED activity, the system sees the device but may not map it. If nothing appears and the LED stays off, treat it as a power or port problem. Try a different cable—some USB cables are charge-only and carry no data.

## Test with a keyboard

Connect a USB keyboard and press arrow keys. If the menu responds, Batocera is running and the issue is isolated to the controller path. If the keyboard also fails, stop here: the problem is input at the system level, not the controller.

## Check input mode

Some controllers have a switch between XInput and DirectInput. Set it to XInput, then reboot. For PlayStation pads, ensure they are not in a Bluetooth-only mode when wired.

## Verification test

After each change, return to the controller configuration screen and press a button. A detected controller will register a name and allow mapping. If it still does not appear, note whether any USB device list shows it—absence there confirms a hardware or port fault.

## Rollback and recovery

If a recent change caused this, revert it: unplug added hubs, return the controller to its previous mode, and reboot. Keep the keyboard attached so you can navigate and shut down safely. For guided diagnosis of your exact **batocera controllers** setup, [Ask for help](/#consult).
