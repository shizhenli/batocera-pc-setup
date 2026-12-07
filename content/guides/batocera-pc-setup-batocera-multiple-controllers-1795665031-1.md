---
title: "Batocera Controller Not Working at the Menu: USB Boot Input Fix"
description: "Controller not detected in Batocera after USB boot? Follow these steps to diagnose input failure at the menu and restore controller detection."
seo_title: "Batocera Multiple Controllers: Fix No Input at Menu (USB Boot)"
seo_description: "Controller not detected in Batocera after USB boot? Follow these steps to diagnose input failure at the menu and restore controller detection."
keywords:
  - "batocera multiple controllers"
date: 2026-12-07T10:59:15+08:00
publishDate: 2026-12-07T10:59:15+08:00
draft: false
categories:
  - "Game Console Boot"
category_slug: "game-console-boot"
---

You boot Batocera from USB, the menu appears, but your controller does nothing—no cursor movement, no button response. This guide fixes that specific failure: controller input not reaching the Batocera menu after USB boot.

![A mini PC, controller, and monitor running a Batocera game](/images/service-detail-960.webp "Batocera x86 PC and television test setup")

## Check physical and connection basics
First, confirm the controller is connected before power-on. For USB, reseat the cable at both ends and try a different port—preferably a rear USB 2.0 port directly on the motherboard, not a hub. For wireless, ensure the receiver is plugged in and the controller is paired and charged. Interpretation: if the controller's LED stays off or the receiver isn't recognized, Batocera cannot see it; try another cable or controller to rule out hardware.

## Verify Batocera sees the device
At the menu, press F4 to open the terminal (or SSH in). Run `lsusb` for USB controllers or `cat /proc/bus/input/devices` for input devices. Look for your controller's name or vendor ID. If it appears, the kernel detects it but EmulationStation isn't mapping it—skip to the next step. If nothing appears, the issue is physical or port-related; repeat the first check.

## Rule out configuration conflicts
If you have multiple controllers connected, Batocera may assign player 1 to an unintended device. Disconnect all but one controller, then reboot. This isolates whether a **batocera multiple controllers** setup is causing the menu to ignore your primary pad. Also check that no keyboard is sending input that overrides the controller.

## Verification test
After isolating one controller, return to the menu and press any button. The cursor should move and selections should respond. If it does, reconnect additional controllers one at a time, testing after each. If input fails again, the last controller added is the conflict.

## Rollback and recovery
If changes to controller mappings caused the issue, delete the controller configuration in `/userdata/system/configs/emulationstation/es_input.cfg` (back it up first) and reboot to regenerate defaults. For persistent problems, [ask for help](/#consult) with your `lsusb` output and Batocera version.
