---
title: "Batocera Controllers: No Input at the Menu? Start Here"
description: "Controller not detected in Batocera? Follow these practical checks to diagnose why no input reaches the menu and restore controller detection."
seo_title: "Batocera Controllers: No Input at the Menu? Start Here"
seo_description: "Controller not detected in Batocera? Follow these practical checks to diagnose why no input reaches the menu and restore controller detection."
keywords:
  - "batocera controllers"
date: 2026-12-05T10:59:17+08:00
publishDate: 2026-12-05T10:59:17+08:00
draft: false
categories:
  - "Game Console Boot"
category_slug: "game-console-boot"
---

You boot Batocera from USB, the menu appears, but your controller does nothing—no cursor movement, no button presses. Before assuming the controller is dead, run this focused diagnosis.

## Check the physical connection first

Unplug the controller and try a different USB port, preferably one directly on the motherboard rather than a hub. If you use a wireless dongle, move it to a front port to rule out interference. Watch the controller's LED: if it never lights, the issue is power or cable, not Batocera. If it lights but still no input, continue.

## Confirm Batocera sees the device

At the menu, press F4 or connect a keyboard and open the terminal. Run `lsusb` and look for your controller's vendor name. If it appears, the hardware is recognized and the problem is mapping. If it does not appear, the controller is not reaching the system—test it on another computer to isolate a hardware fault.

## Rule out a mapping conflict

A previous configuration can block new input. In the terminal, check `/userdata/system/configs/` for controller profiles. Rename any recent profile to `.bak` and reboot. This forces Batocera to re-detect **batocera controllers** from scratch.

## Verification test

After rebooting, return to the main menu and press any button on the controller. The selection highlight should move. If it does, detection is restored. If not, repeat the `lsusb` check to confirm whether the device is still missing.

## Rollback note

If renaming the profile did not help, restore the `.bak` file to its original name so your previous mapping is not lost, then seek guided diagnosis via

![A mini PC, controller, and monitor running a Batocera game](/images/service-detail-960.webp "Batocera x86 PC and television test setup")

[Ask for help](/#consult).
