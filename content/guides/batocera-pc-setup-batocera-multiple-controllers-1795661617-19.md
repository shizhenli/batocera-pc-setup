---
title: "Batocera Multiple Controllers: Menu Input Lost on USB Boot"
description: "Batocera boots from USB but no controller input reaches the menu. Diagnose the controller-not-detected step with exact checks, a verification test, and a recovery note."
seo_title: "Batocera Multiple Controllers Not Working at Menu: USB Boot Fix"
seo_description: "Batocera boots from USB but no controller input reaches the menu. Diagnose the controller-not-detected step with exact checks, a verification test, and a recovery note."
keywords:
  - "batocera multiple controllers"
date: 2026-12-03T08:59:17+08:00
publishDate: 2026-12-03T08:59:17+08:00
draft: false
categories:
  - "Game Console Boot"
category_slug: "game-console-boot"
---

You booted Batocera from a USB stick, the menu appears, but no controller input reaches it and you are stuck at the controller is not detected step. Let's diagnose this in order instead of guessing.

## Confirm the controller is seen by the PC

Unplug and replug the controller, then watch its LED. A steady light means it has power; a blinking light usually means it is pairing or not enumerated. If the LED never lights, try a different USB port, preferably a rear port directly on the motherboard rather than a hub. Result interpretation: no light at all points to power or cable, while a light with no menu response points to input mapping.

## Check whether Batocera enumerates the device

Boot to the menu, then open the controller configuration screen from the main menu. If the screen asks you to press a button and nothing registers, the device is not enumerated. If it registers there but not in the menu, the mapping is incomplete. This distinction matters when you run **batocera multiple controllers**, because one unenumerated pad can block the whole input chain.

## Verification test

Disconnect every controller except one, reboot, and try the menu again. If that single pad works, reconnect the others one at a time, rebooting between each. The pad that breaks input is your culprit.

## Recovery note

If a bad mapping persists, delete the controller configuration from the system settings and redo it from scratch. Keep your USB stick's config backup so you can restore the previous state if the redo fails. If the single-pad test still shows no input,

![A mini PC, controller, and monitor running a Batocera game](/images/service-detail-960.webp "Batocera x86 PC and television test setup")

[Ask for help](/#consult) with your controller model and port type.
