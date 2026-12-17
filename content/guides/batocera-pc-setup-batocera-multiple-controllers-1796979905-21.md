---
title: "Batocera Multiple Controllers: Restore Input When the Menu Ignores Every Pad"
description: "Batocera boots from USB but no controller input reaches the menu. Diagnose multiple controllers step by step and restore detection without reinstalling."
seo_title: "Batocera Multiple Controllers Not Working: Fix No Input at Menu"
seo_description: "Batocera boots from USB but no controller input reaches the menu. Diagnose multiple controllers step by step and restore detection without reinstalling."
keywords:
  - "batocera multiple controllers"
date: 2026-12-17T10:59:16+08:00
publishDate: 2026-12-17T10:59:16+08:00
draft: false
categories:
  - "Game Console Boot"
category_slug: "game-console-boot"
---

You boot Batocera from a USB stick with a controller connected, but the menu appears and no button press registers.

## Confirm the failure before changing anything

Unplug every controller except one, then reboot. If that single pad works, the problem is how Batocera enumerates **batocera multiple controllers** at startup, not the controller itself. If it still fails, move to the next check.

## Check the input layer, not the gamepad

At the menu, press a key on a USB keyboard. If the keyboard navigates, Batocera is running and only gamepad input is missing. If neither works, the system is frozen and this is a different fault.

Next, test the controller on another machine or in a different USB port. A pad that shows no light and no response elsewhere is likely faulty or unpowered. A pad that works elsewhere but not here points to Batocera's controller configuration.

## Reset the controller profile

Boot with only one controller attached. When EmulationStation asks you to hold a button to configure, do so. Complete the mapping for that single pad, then reboot and attach the second controller. Configure it only after the first is recognised. This avoids two pads competing during the initial detection window.

## Verification test

After configuring one pad, open a game and confirm movement and a menu button work. Then add the second controller and repeat. If both respond independently, detection is restored.

## Rollback note

If a bad mapping makes the menu unusable, remove the controller configuration file from the boot partition's config directory and reboot to trigger the setup prompt again.

![A mini PC, controller, and monitor running a Batocera game](/images/service-detail-960.webp "Batocera x86 PC and television test setup")

If the menu still ignores every pad after these checks, [Ask for help](/#consult) with your controller models and USB port details.
