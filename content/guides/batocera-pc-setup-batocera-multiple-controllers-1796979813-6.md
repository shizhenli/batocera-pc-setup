---
title: "Batocera Multiple Controllers: Fix One Controller Not Registering at the Menu"
description: "A practical fix for when Batocera boots from USB but your controllers are not detected at the menu. Step-by-step checks, result interpretation, and a verification test."
seo_title: "Batocera Multiple Controllers Not Detected: Fix Input at the Menu"
seo_description: "A practical fix for when Batocera boots from USB but your controllers are not detected at the menu. Step-by-step checks, result interpretation, and a verification test."
keywords:
  - "batocera multiple controllers"
date: 2026-12-13T10:59:15+08:00
publishDate: 2026-12-13T10:59:15+08:00
draft: false
categories:
  - "Game Console Boot"
category_slug: "game-console-boot"
---

## When only one controller answers

You boot Batocera from a USB stick with a controller plugged in, but the menu ignores it, and adding a second pad changes nothing. Before you rebuild anything, confirm whether the input layer sees any device at all.

## Check what the system reports

With the menu visible, press a button on each controller one at a time. If nothing moves, the problem is detection, not mapping. Next, look at the controller LEDs: a pad that never lights usually has no power or data link, so try another USB port, ideally a rear port directly on the motherboard rather than a hub. Then open the controller configuration screen from the main menu and note whether the list is empty or shows a device. An empty list means the kernel sees no input device; a listed but unresponsive device points to a mapping problem instead.

## Isolate the variable

Unplug every controller, reboot, and connect one pad only. If it responds, add the second and recheck. This tells you whether the fault is a single cable, a single pad, or the port itself. Swap cables between pads to confirm. If you are setting up **batocera multiple controllers** for a two-player session, test each pad alone first so a bad cable cannot masquerade as a software fault.

## Verification test

After any change, return to the main menu and press a direction on each pad in turn. Success means every connected controller moves the selection without reconfiguring. If only one works, the remaining pad is the failing element.

## Rollback note

If a recent controller configuration change caused this, restore your previous configuration from the backup you made before editing, or remove the custom mapping file and reboot to return to defaults.

![A mini PC, controller, and monitor running a Batocera game](/images/service-detail-960.webp "Batocera x86 PC and television test setup")

If the list stays empty after these checks, [Ask for help](/#consult) with your port layout and pad models.
