---
title: "Batocera Controllers Not Working at the Menu: Confirm Input Before You Rebuild"
description: "Controller not detected in Batocera at the menu? Run these checks to confirm input, isolate the cause, and recover without rebuilding your USB setup."
seo_title: "Batocera Controllers Not Detected: Diagnose No Input at the Menu"
seo_description: "Controller not detected in Batocera at the menu? Run these checks to confirm input, isolate the cause, and recover without rebuilding your USB setup."
keywords:
  - "batocera controllers"
date: 2026-12-01T08:59:19+08:00
publishDate: 2026-12-01T08:59:19+08:00
draft: false
categories:
  - "Game Console Boot"
category_slug: "game-console-boot"
---

You boot Batocera from USB, the menu appears, but your controller sends no input and you are stuck before you can even start a diagnosis.

## Confirm the controller is actually silent

Unplug and replug the controller, then wait ten seconds. If the menu highlight does not move at all, input is not reaching Batocera. If it moves briefly and stops, you have a different fault. Note which one you see before continuing.

## Check the physical layer first

Try a different USB port, preferably one directly on the PC rather than a hub. Swap the cable if it detaches. On a wired pad, watch for the controller LED: if it never lights, the PC is not powering or enumerating it, so the problem is upstream of Batocera. If it lights but the menu stays still, the device is seen but not mapped.

## Rule out the boot medium

Reboot and open the boot menu. If the same controller works in another OS on the same machine, the hardware is fine and the issue sits in Batocera's input configuration. If it fails everywhere, stop here and treat it as a hardware or cable fault.

## Verification test

Return to the Batocera menu and press a direction plus a face button. The highlight should move and a selection should register. That confirms input is restored. If nothing changes, the controller is still not detected and further configuration is needed.

## Recovery note

Before editing any configuration files, back up your Batocera userdata folder to another drive. If a change makes boot or input worse, restore that backup and reboot from the USB.

If these steps leave you at the same silent menu, the **batocera controllers** mapping needs a closer look.

![A mini PC, controller, and monitor running a Batocera game](/images/service-detail-960.webp "Batocera x86 PC and television test setup")

[Ask for help](/#consult) with your controller model and what you observed at each check.
