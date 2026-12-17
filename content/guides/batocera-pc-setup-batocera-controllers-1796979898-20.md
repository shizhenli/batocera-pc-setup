---
title: "Batocera Controllers Not Detected: Diagnose No Input at the USB Boot Menu"
description: "Troubleshoot Batocera controllers not detected when booting from USB: check connection, power, and mode, then verify input and recover safely."
seo_title: "Batocera Controllers Not Detected: Fix No Input at the USB Boot Menu"
seo_description: "Troubleshoot Batocera controllers not detected when booting from USB: check connection, power, and mode, then verify input and recover safely."
keywords:
  - "batocera controllers"
date: 2026-12-17T08:59:19+08:00
publishDate: 2026-12-17T08:59:19+08:00
draft: false
categories:
  - "Game Console Boot"
category_slug: "game-console-boot"
---

You boot Batocera from a USB stick and reach the menu, but your controller sends no input, so you cannot select anything.

![A mini PC, controller, and monitor running a Batocera game](/images/service-detail-960.webp "Batocera x86 PC and television test setup")

## Check the physical connection and power first

Unplug the controller and plug it into a different USB port, preferably one directly on the PC rather than a hub. If it is wireless, confirm the receiver is seated and the controller has fresh batteries or a charge. A controller that lights up is not proof of data transfer; some devices charge-only over certain cables. Use a known data cable for wired pads.

## Confirm the controller mode

Many modern controllers default to a mode Batocera may not map at the menu. Put the pad into its standard gamepad mode: on PlayStation-style pads, avoid the extended mode unless needed; on Switch-style pads, try wired mode. Then reboot Batocera from the USB stick so it re-detects input at startup.

## Interpret the result precisely

If the menu now responds, the issue was connection or mode, and you can proceed. If still nothing, test the same controller and cable on another computer to rule out hardware. If it works there, the problem is Batocera's input detection on this boot. If it fails there too, replace the cable or controller before changing settings.

## Verification test

After any change, restart Batocera and press a direction and a face button at the main menu. The highlight should move and a selection should register without delay. Repeat once after a full power cycle to confirm the fix holds.

## Rollback and recovery

If a change makes things worse, shut down, remove the USB stick, and boot your normal system. Reconnect the controller there to confirm it still works, then return to Batocera with the previous cable and port. For guided diagnosis of **batocera controllers** that stay silent at the menu, [Ask for help](/#consult).
