---
title: "Batocera Controllers: No Input at the Menu? Check This First"
description: "Controller not detected in Batocera? Follow these checks to diagnose USB, port, and kernel issues before the menu, plus a verification test and recovery steps."
seo_title: "Batocera Controllers Not Working: No Input at Menu Fix"
seo_description: "Controller not detected in Batocera? Follow these checks to diagnose USB, port, and kernel issues before the menu, plus a verification test and recovery steps."
keywords:
  - "batocera controllers"
date: 2026-12-09T10:59:16+08:00
publishDate: 2026-12-09T10:59:16+08:00
draft: false
categories:
  - "Game Console Boot"
category_slug: "game-console-boot"
---

You boot Batocera from USB, the menu appears, but your controller sends no input. Before assuming the controller is dead, isolate whether Batocera sees it at all.

![A mini PC, controller, and monitor running a Batocera game](/images/service-detail-960.webp "Batocera x86 PC and television test setup")

## Check the physical connection and port
Unplug the controller and try a different USB port, preferably a rear port directly on the motherboard rather than a hub or front-panel header. Reboot and watch the boot text. If the controller's LED never lights, the problem is power or cable, not Batocera. If it lights but input still fails, continue.

## Confirm the kernel detects the device
At the menu, switch to a terminal with a keyboard (Ctrl+Alt+F3 on most builds). Run `lsusb` and look for your controller's vendor name or a generic gamepad entry. If it appears, the hardware is visible and the issue is mapping or driver-related. If it does not appear, the port or cable is still suspect. For Bluetooth pads, run `bluetoothctl` and check whether the device is paired and connected; an unpaired pad will never reach the menu.

## Test with a known-good input
Connect a wired keyboard and confirm arrow keys move the menu. This proves Batocera's input layer works and narrows the fault to the controller. Then reconnect the controller and run `dmesg | tail` after plugging it in. A burst of USB errors means a failing cable or port; silence means no enumeration.

## Verification test
Reboot with only the controller attached. If the menu responds, the fix holds. If not, repeat `lsusb` once more to confirm whether enumeration changed.

## Rollback and recovery
If a recent config change caused this, restore your previous batocera.conf from backup or rename the current one so Batocera regenerates defaults. Keep a keyboard attached until input is confirmed. For a guided diagnosis of your exact **batocera controllers** setup, [ask for help](/#consult).
