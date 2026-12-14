---
title: "Batocera Controller Not Detected on USB Boot: Diagnose Input Before the Menu"
description: "Fix Batocera controller not detected when booting from USB: check USB port, cable, controller mode, and verify input at the menu with a controlled test."
seo_title: "Batocera Controller Not Detected on USB Boot: Input Diagnosis"
seo_description: "Fix Batocera controller not detected when booting from USB: check USB port, cable, controller mode, and verify input at the menu with a controlled test."
keywords:
  - "batocera controller not detected"
date: 2026-12-14T10:59:15+08:00
publishDate: 2026-12-14T10:59:15+08:00
draft: false
categories:
  - "Game Console Boot"
category_slug: "game-console-boot"
---

You boot Batocera from a USB stick, the menu appears, but your controller does nothing—no cursor movement, no button response. This is the point where a controlled diagnosis saves time.

![A mini PC, controller, and monitor running a Batocera game](/images/service-detail-960.webp "Batocera x86 PC and television test setup")

## Check the physical connection first
Unplug the controller and try a different USB port, preferably a rear port directly on the motherboard rather than a front-panel hub. If your controller uses a cable, swap the cable. Result interpretation: if the controller's LED lights up or the PC makes a USB connect sound, power is reaching it; if nothing changes, the issue is likely cable, port, or controller hardware.

## Confirm the controller mode
Many controllers have a switch or button combination for XInput, DirectInput, or PS mode. Set it to XInput (or the mode recommended for PC) and reconnect. In Batocera, open the main menu with a keyboard if available and check whether any input is registered under controller settings. If the controller appears but buttons are wrong, the mode is mismatched; if it does not appear at all, continue below.

## Test with a known-good device
Connect a different controller or a wired keyboard. If the keyboard navigates the menu, Batocera itself is working and the problem is isolated to the original controller. If no input works at all, the USB boot environment may not be loading input drivers—try reflashing the USB or using a different image.

## Verification test
After any change, reboot Batocera and press a direction on the controller at the menu. Success means the cursor moves without a keyboard. If it still fails, note whether the controller LED is on and whether any USB device appears in the system.

## Rollback and recovery
If a recent configuration change caused the issue, restore your previous Batocera configuration backup or reflash the USB to a clean image. Keep a keyboard connected so you can always recover the menu.

If the **batocera controller not detected** step still blocks you after these checks, [Ask for help](/#consult) with your controller model and USB port details.
