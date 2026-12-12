---
title: "Batocera Controller Not Detected at the Menu: A Step-by-Step USB Boot Diagnosis"
description: "Controller not detected when booting Batocera from USB? Follow these practical checks to diagnose input before the menu and restore controller detection."
seo_title: "Batocera Controller Not Detected at the Menu: A Step-by-Step USB Boot Diagnosis"
seo_description: "Controller not detected when booting Batocera from USB? Follow these practical checks to diagnose input before the menu and restore controller detection."
keywords:
  - "batocera controllers"
date: 2026-12-12T10:59:18+08:00
publishDate: 2026-12-12T10:59:18+08:00
draft: false
categories:
  - "Game Console Boot"
category_slug: "game-console-boot"
---

You boot Batocera from a USB stick, the menu appears, but your controller presses do nothing. Before assuming the controller is broken, work through this controlled diagnosis to confirm whether Batocera sees any input device at all.

## Check physical connection and mode

Unplug and reseat the controller, then try a different USB port directly on the PC rather than a hub. If it is wireless, connect it by cable first. Watch the controller LED: a solid light usually means it has power, but that does not confirm data. If the LED never lights, the issue is power or cable, not Batocera. If it lights but stays solid without pairing activity, the controller may be in the wrong mode.

## Confirm the controller is seen by the system

At the Batocera menu, press a keyboard key such as Enter or an arrow key. If the menu responds, the system is running and only controller input is missing. This separates a display or boot failure from an input failure. Next, try a second controller or a different cable. If a second device works, the original controller or its cable is the fault. If neither works, the problem is on the Batocera side.

## Verification test

Reboot once with only the controller connected and no other USB devices except the boot stick. At the menu, press a direction and a face button. If the highlight moves or a sound plays, input is restored. If nothing changes, the controller is still not detected and you should stop repeating reboots.

## Rollback and recovery

If you changed controller settings or mappings before this happened, revert to the previous configuration or remove the custom mapping file, then reboot. Keep the USB stick unchanged so you can return to a known state.

![A mini PC, controller, and monitor running a Batocera game](/images/service-detail-960.webp "Batocera x86 PC and television test setup")

If these checks leave you stuck, [ask for help](/#consult) with your controller model and connection type so the **batocera controllers** input issue can be diagnosed further.
