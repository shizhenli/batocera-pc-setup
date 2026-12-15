---
title: "Batocera USB Not Booting: Diagnose Before You Rebuild"
description: "PC skips your Batocera USB and returns to the existing OS? Follow these checks to confirm the boot order, USB integrity, and firmware mode before rebuilding."
seo_title: "Batocera USB Not Booting: Diagnose Before You Rebuild"
seo_description: "PC skips your Batocera USB and returns to the existing OS? Follow these checks to confirm the boot order, USB integrity, and firmware mode before rebuilding."
keywords:
  - "batocera usb not booting"
date: 2026-12-15T10:59:16+08:00
publishDate: 2026-12-15T10:59:16+08:00
draft: false
categories:
  - "Game Console Boot"
category_slug: "game-console-boot"
---

## Troubleshooting

You plug in your Batocera USB, reboot the PC, and it either skips the drive or drops straight back into the existing OS, leaving you stuck before any controlled diagnosis. Start by entering the firmware boot menu (usually F12, F11, or Esc at power-on) and selecting the USB entry manually. If the USB name appears, the drive is detected; if it does not, move to the next check. Next, verify the USB was written correctly: the first partition should be FAT32 and contain a bootloader file such as bootx64.efi or syslinux.cfg. If those files are missing, rewrite the image with a tool like balenaEtcher or Rufus in DD mode. Then check firmware mode: enable UEFI or Legacy/CSM to match how the image was written, and disable Secure Boot if it blocks the drive. Also confirm the USB is first in the boot order and that Fast Boot is off. A common cause of **batocera usb not booting** is a half-written image, so re-flashing is often the fastest fix. For a verification test, power off, remove other USB devices, insert the Batocera drive, and boot while tapping the boot-menu key. Select the USB and watch for the Batocera splash; if it loads, the issue was boot order or firmware mode. If it still returns to the OS, try another USB port (preferably rear USB 2.0) and a different drive. Before making changes, note your current boot order so you can restore it. If you need guided help, [Ask for help](/#consult).

![A mini PC, controller, and monitor running a Batocera game](/images/service-detail-960.webp "Batocera x86 PC and television test setup")
