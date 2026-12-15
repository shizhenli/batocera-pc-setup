---
title: "Batocera Controllers Undetected on USB Boot: Run a Port and Mode Check First"
description: "Batocera boots from USB but your controller sends no input to the menu. Run a port, cable, and mode check to confirm whether the controller is detected before changing settings."
seo_title: "Batocera Controllers Undetected on USB Boot: Port and Mode Check"
seo_description: "Batocera boots from USB but your controller sends no input to the menu. Run a port, cable, and mode check to confirm whether the controller is detected before changing settings."
keywords:
  - "batocera controllers"
date: 2026-12-15T08:59:17+08:00
publishDate: 2026-12-15T08:59:17+08:00
draft: false
categories:
  - "Game Console Boot"
category_slug: "game-console-boot"
---

## The scenario

You boot Batocera from a USB stick, the menu appears, but your controller does nothing, and you are stuck at the controller is not detected step without a controlled diagnosis.

## Check the physical connection first

Unplug the controller and move it to a rear USB port directly on the motherboard, not a front-panel hub or extension cable. Power off, reconnect, and boot again. If input returns, the port or hub was the fault and nothing else needs changing.

If it still fails, try a different cable if the controller is wired, or fresh batteries if wireless. A charge-only cable is a common cause of no input.

## Confirm the input mode

Many controllers ship in a mode the PC does not read by default. Put the controller into its standard PC or XInput mode using the manufacturer's button combination, then reboot Batocera. Watch the menu during boot: if the controller is detected, Batocera usually shows a brief mapping prompt or the menu responds to the d-pad.

## Verification test

After each change, boot to the main menu and press the d-pad and a face button. If the highlight moves, the **batocera controllers** path is working and you can finish mapping in the controller settings. If nothing moves, the controller is still not reaching the system, so stop changing emulator settings and diagnose the connection instead.

## Rollback note

If you edited any controller configuration while testing, restore the previous file or revert the change before your next boot, so a bad edit does not mask a hardware fault.

![A mini PC, controller, and monitor running a Batocera game](/images/service-detail-960.webp "Batocera x86 PC and television test setup")

If the checks above leave you with no input, [Ask for help](/#consult) with your controller model, connection type, and port used.
