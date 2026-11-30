---
title: "Batocera Multiple Controllers: Why Your Controller Isn't Detected at the Menu"
description: "Controller not detected in Batocera after booting from USB? Follow these step-by-step checks to diagnose input issues and restore menu control."
seo_title: "Batocera Multiple Controllers: Fix Controller Not Detected at Menu"
seo_description: "Controller not detected in Batocera after booting from USB? Follow these step-by-step checks to diagnose input issues and restore menu control."
keywords:
  - "batocera multiple controllers"
date: 2026-11-30T10:59:19+08:00
publishDate: 2026-11-30T10:59:19+08:00
draft: false
categories:
  - "Game Console Boot"
category_slug: "game-console-boot"
---

You boot Batocera from USB with a controller connected, but the menu appears and no button press registers, leaving you stuck at the controller is not detected step.

## Check Physical and Port Connections

Start by verifying the controller is fully plugged in or paired. For USB, try a different port—preferably a rear port directly on the motherboard, not a hub. For Bluetooth, ensure the controller is in pairing mode and Batocera's Bluetooth service is active. If you have **batocera multiple controllers** connected, disconnect all but one to rule out conflicts. A solid light on the controller indicates power; a blinking light often means it is not paired or recognized.

## Interpret Input Detection Results

Boot Batocera and watch the initial splash. If the controller's LED stays off, the system is not receiving power or data—try another cable. If the LED is on but the menu ignores input, the controller may be recognized as an unknown device. Access a terminal via keyboard (if available) and run `lsusb` or `dmesg | grep -i input` to see if the controller appears. No entry means a hardware or cable issue; an entry with errors suggests a driver or configuration problem.

## Verification Test

After adjusting connections, reboot and press a button during the boot menu. If the Batocera menu highlights respond, input is restored. Test each controller individually to confirm which one fails.

## Rollback and Recovery

If changes cause instability, revert to your previous configuration by restoring a backup of the boot partition or re-flashing the USB image. Keep a keyboard handy as a fallback to navigate menus.

If the controller still isn't detected,

![A mini PC, controller, and monitor running a Batocera game](/images/service-detail-960.webp "Batocera x86 PC and television test setup")

[Ask for help](/#consult) for a guided diagnosis.
