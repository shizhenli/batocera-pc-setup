---
title: "Batocera USB Not Booting: Fix the Image, Boot Mode, and Drive"
description: "Diagnose a Batocera USB that will not boot: verify the image and checksum, fix BIOS or UEFI boot mode, repair the partition layout, and roll back safely."
seo_title: "Batocera USB Not Booting: Image, Boot Mode, and Drive Fixes"
seo_description: "Diagnose a Batocera USB that will not boot: verify the image and checksum, fix BIOS or UEFI boot mode, repair the partition layout, and roll back safely."
keywords:
  - "batocera usb not booting"
date: "2026-11-13"
publishDate: "2026-11-13"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Game Console Boot"
category_slug: "game-console-boot"
---

A Batocera USB stick that refuses to boot usually fails for one of three reasons: the image was written incorrectly, the PC is booting in the wrong mode (BIOS versus UEFI), or the drive itself is faulty or too slow to enumerate. When **batocera usb not booting** is the symptom, start by confirming what the firmware actually sees before reinstalling anything.

## Quick triage: match the symptom to the first check

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| USB never appears in the boot menu | Drive not enumerated, Secure Boot blocking, or CSM disabled | Firmware boot menu (F12/F11/F8/Esc) and USB device list |
| USB appears but returns to firmware menu | Wrong boot mode (legacy image on UEFI-only board) | Boot mode setting and partition table type |
| "No bootable device" or blinking cursor | Image written to the wrong device or truncated write | Re-verify the image with a checksum and rewrite |
| Boots to a black screen after the logo | Display handoff or GPU driver issue, not the USB | See the black screen guide linked below |
| Boots on one PC, fails on another | Firmware mode or USB 3.0 controller differences | Test a USB 2.0 port and compare firmware settings |

## Confirm the image and the write before touching firmware

Most failed boots trace back to the write step, not the hardware. Verify the downloaded file first.

```bash
# Linux/macOS: compare against the published checksum
sha256sum batocera-x86_64-*.img.gz
# or on macOS
shasum -a 256 batocera-x86_64-*.img.gz
```

If the hash does not match the value on the Batocera download page, discard the file and download again. A partial download writes a truncated image that looks fine in a file manager but has no valid bootloader.

On Windows, use Raspberry Pi Imager, balenaEtcher, or Rufus in DD mode. Do not use Rufus in ISO mode for Batocera images, and do not copy files onto a FAT32 partition by hand. On Linux, write with `dd` and confirm the device name twice:

```bash
lsblk -o NAME,SIZE,MODEL,TRAN
sudo dd if=batocera-x86_64-*.img of=/dev/sdX bs=4M status=progress conv=fsync
sync
```

Replace `/dev/sdX` with the USB device, never a partition such as `/dev/sdX1`. After writing, the drive should show a small FAT boot partition plus a larger Batocera data partition. If only one partition exists, the write failed.

## Check boot mode, Secure Boot, and the drive itself

Enter firmware setup (usually Del, F2, or F10 at power-on) and confirm three things:

1. **Boot mode.** Batocera x86 images support both legacy BIOS and UEFI, but the board must match the image's partition layout. If the drive has a GPT layout, boot UEFI; if it has an MBR layout, enable CSM/legacy support or rewrite the image for UEFI.
2. **Secure Boot.** Disable it. Batocera's bootloader is not signed for Secure Boot, and the firmware will silently skip the drive.
3. **USB boot priority.** Enable USB boot and move the USB entry above the internal disk, or use the one-time boot menu each time.

Also test the drive in a USB 2.0 port. Some USB 3.0 controllers fail to enumerate during early boot, and a stick that works in the OS may not be visible to the firmware. If the drive is not listed at all, try a different stick; cheap or failing flash media is a common cause of intermittent boots.

If the PC reaches the Batocera logo and then goes dark, the USB booted successfully and the problem is downstream. Work through [Batocera Black Screen After Boot: Isolate the Display Handoff](/guides/batocera-pc-setup-batocera-black-screen-after-boot-1794659368-2/) before rewriting the image again. If the system boots but the menu ignores your pad, see [Batocera Controller Not Detected: Fix No Input at the Menu](/guides/batocera-pc-setup-batocera-controller-not-detected-1794645620-1/).

## Safe repair sequence and verification

Work in this order so you can tell which change fixed the boot:

1. Re-verify the checksum and rewrite the image with a known-good tool.
2. Disable Secure Boot and set the correct boot mode.
3. Test in a USB 2.0 port with only the target drive attached.
4. If it still fails, check the firmware boot log or the Batocera logs after a partial boot. On a system that reaches the OS, logs live under `/userdata/system/logs/` and the boot log is at `/var/log/boot.log`.

**Verification pass condition:** the firmware lists the USB device, the Batocera splash appears, and the system reaches the main menu with a working display and input. Anything short of that is not a pass; do not move on to configuration changes until the boot itself is stable.

**Backup and rollback:** before changing firmware settings, photograph or note the current boot mode, Secure Boot state, and boot order so you can restore them. Keep the original working image file and its checksum. If a firmware change prevents booting the internal disk, re-enter setup and restore the previous values. If a rewritten USB still fails, fall back to the last image that booted and test one variable at a time.

For machines with unusual firmware, multiple controllers, or locked BIOS settings, the [diagnostic kit](/diagnostic-kit/) covers the deeper checks. If you would rather have the boot chain reviewed directly, you can [request a consultation](/#consult).

![A mini PC, controller, and monitor running a Batocera game](/images/service-detail-960.webp "Batocera x86 PC and television test setup")

## FAQ

### Why does my Batocera USB show in Windows but not in the boot menu?

Windows reads the data partition, but the firmware needs a valid bootloader on the boot partition and USB boot enabled. Check that Secure Boot is off, USB boot is enabled, and the drive is in a USB 2.0 port. If it still does not appear, rewrite the image; a truncated write leaves the data partition intact but the bootloader missing.

### Should I use BIOS or UEFI mode for Batocera?

Match the mode to the image's partition layout. GPT images boot in UEFI mode; MBR images need legacy/CSM support. Pick one mode, disable the other if the firmware allows it, and keep it consistent across tests so you are not chasing two variables at once.

### Can a slow USB stick cause Batocera not to boot?

Yes. Some drives take too long to enumerate or time out during early boot, especially on USB 3.0 controllers. Test a different stick and a USB 2.0 port before assuming the image is bad.

### Does Batocera need Secure Boot disabled?

Yes. The bootloader is not signed for Secure Boot, so firmware will skip the drive. Disable Secure Boot in setup and retest before changing anything else.
