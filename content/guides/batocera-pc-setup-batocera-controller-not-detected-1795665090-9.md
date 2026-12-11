---
title: "Batocera Controller Not Detected: Fix It Before the Menu"
description: "Troubleshoot a controller that is not detected in Batocera when booting from USB, with checks to confirm input reaches the menu."
seo_title: "Batocera Controller Not Detected: Fix It Before the Menu"
seo_description: "Troubleshoot a controller that is not detected in Batocera when booting from USB, with checks to confirm input reaches the menu."
keywords:
  - "batocera controller not detected"
date: 2026-12-11T08:59:17+08:00
publishDate: 2026-12-11T08:59:17+08:00
draft: false
categories:
  - "Game Console Boot"
category_slug: "game-console-boot"
---

You've booted Batocera from USB, but the menu sits there and your controller does nothing. This is the controller is not detected step, and we'll work through it calmly before changing anything major.

![A mini PC, controller, and monitor running a Batocera game](/images/service-detail-960.webp "Batocera x86 PC and television test setup")

## Check the physical connection first

Unplug and replug the controller directly into the PC, not through a hub. If it's wireless, confirm the receiver is seated and the controller is paired or charged. Watch the controller's LED: a solid light usually means it has power, but not necessarily that Batocera sees input. Try a different USB port, preferably one on the back of the PC.

## Test input at the boot level

Reboot and, if your PC supports it, open the BIOS/UEFI and check whether the controller responds there. If it doesn't, the issue is before Batocera. If it does, Batocera is starting but not receiving input. Next, boot Batocera and press a button during the splash screen. If the menu appears but ignores you, the controller is likely recognized as a device but not mapped.

## Rule out mapping and mode

Some controllers have a switch between XInput and DirectInput. Set it to XInput and retry. If you have another controller, plug it in; if that one works, the first controller's mode or cable is the problem. This confirms whether the **batocera controller not detected** symptom is specific to one device.

## Verification test

After any change, reboot and press a direction on the controller at the menu. The selection should move. If it does, input is restored. If not, note whether the LED is on and whether the BIOS test worked.

## Rollback and recovery

If you changed controller settings or mappings, revert them before rebooting again. Keep the USB drive unchanged so you can retry cleanly. If the checks point to a configuration issue you can't isolate, [ask for help](/#consult) with your controller model and what the BIOS test showed.
