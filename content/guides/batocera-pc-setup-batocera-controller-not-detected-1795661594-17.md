---
title: "Batocera Controller Not Detected at the Menu: A Step-by-Step Diagnosis"
description: "Controller not detected in Batocera after booting from USB? Follow these practical checks to diagnose and restore input at the menu."
seo_title: "Batocera Controller Not Detected at the Menu: A Step-by-Step Diagnosis"
seo_description: "Controller not detected in Batocera after booting from USB? Follow these practical checks to diagnose and restore input at the menu."
keywords:
  - "batocera controller not detected"
date: 2026-12-02T08:59:19+08:00
publishDate: 2026-12-02T08:59:19+08:00
draft: false
categories:
  - "Game Console Boot"
category_slug: "game-console-boot"
---

You boot Batocera from a USB stick, the menu appears, but your controller does nothing—no cursor movement, no button response—and you're stuck at the controller is not detected step.

## Check the Physical Connection First

Start by reseating the controller cable or USB dongle. Try a different USB port, preferably one directly on the motherboard rather than a hub. If you're using a wireless controller, ensure it's paired and charged. Then reboot Batocera and watch the boot text: if the controller is recognized, you'll see a line like `usb 1-1: new gamepad` or similar. If nothing appears, the system isn't seeing the device at the hardware level.

## Verify the Controller in Another Environment

Boot the same PC into its normal operating system (or another computer) and test the controller. If it works there, the issue is Batocera's configuration or the USB port. If it fails everywhere, the controller or cable is faulty. This isolates whether the problem is hardware or software.

## Check Batocera's Controller Configuration

From the main menu, go to Controller Settings and see if any device is listed. If it's empty, Batocera hasn't detected the controller. Try unplugging and replugging while on this screen—sometimes hot-plugging triggers detection. If a device appears but buttons don't respond, you may need to remap it.

## Verification Test

After any change, reboot and attempt to navigate the menu with the controller. Success means the cursor moves and buttons select items. If not, proceed to the next check.

## Rollback and Recovery

If you modified configuration files, revert to the previous version or restore a backup of your Batocera user data. This prevents a misconfiguration from blocking input entirely.

If the **batocera controller not detected** issue persists after these steps, [ask for help](/#consult) for a guided diagnosis.

![A mini PC, controller, and monitor running a Batocera game](/images/service-detail-960.webp "Batocera x86 PC and television test setup")
