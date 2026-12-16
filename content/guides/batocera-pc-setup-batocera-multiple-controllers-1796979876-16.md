---
title: "Batocera Multiple Controllers Not Detected: Restore Controller Input at the Menu"
description: "Step-by-step troubleshooting when Batocera boots from USB but no controller input reaches the menu. Diagnose USB, Bluetooth, and configuration issues to restore controller detection."
seo_title: "Fix Batocera Multiple Controllers Not Detected at Menu"
seo_description: "Step-by-step troubleshooting when Batocera boots from USB but no controller input reaches the menu. Diagnose USB, Bluetooth, and configuration issues to restore controller detection."
keywords:
  - "batocera multiple controllers"
date: 2026-12-16T08:59:17+08:00
publishDate: 2026-12-16T08:59:17+08:00
draft: false
categories:
  - "Game Console Boot"
category_slug: "game-console-boot"
---

You boot Batocera from a USB stick with a controller connected, but the menu appears and no button press registers. This article focuses on the specific failure where the controller is not detected before any controlled diagnosis is completed.

## Confirm the Controller Is Seen by the System

Start by checking whether Batocera recognizes any input device at all. Connect only one controller by USB, then open the main menu with a keyboard if you have one. Go to Controller Settings and look at the detected devices list. If the list is empty, the problem is at the USB or kernel level, not the mapping. If your controller appears but does not respond, skip to the mapping check below.

## Check USB Ports and Power

Move the controller to a different USB port, preferably one directly on the motherboard rather than a hub. Reboot and recheck the detected devices list. If the controller now appears, the original port or hub was the cause. If it still does not appear, try a different cable or a known-good controller to rule out hardware.

## Verify Multiple Controller Handling

When you connect more than one controller, Batocera may assign them in an unexpected order. Disconnect all but one, confirm it works, then add the second. If the second controller is not detected, test it alone. This isolates whether the issue is with a specific device or with how **batocera multiple controllers** are enumerated.

## Verification Test

After any change, reboot and press a button on each connected controller at the menu. Each should navigate the interface. If only one works, repeat the isolation step above.

## Rollback and Recovery

If a configuration change breaks input entirely, boot with a keyboard, open Controller Settings, and reset mappings to default. Keep a backup of your batocera.conf before editing.

![A mini PC, controller, and monitor running a Batocera game](/images/service-detail-960.webp "Batocera x86 PC and television test setup")

If the controller still is not detected after these checks, [Ask for help](/#consult) with your detected devices list and controller model.
