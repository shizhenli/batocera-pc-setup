---
title: "Batocera Controller Not Detected: Restore Input at the Menu"
description: "Trace why Batocera ignores a wired or wireless controller, from USB enumeration to EmulationStation input config, with safe rollback steps."
seo_title: "Batocera Controller Not Detected: Diagnose Input at the Menu"
seo_description: "Trace why Batocera ignores a wired or wireless controller, from USB enumeration to EmulationStation input config, with safe rollback steps."
keywords:
  - "batocera controller not detected"
date: "2026-11-14T19:16:21+08:00"
publishDate: "2026-11-14T19:16:21+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Game Console Boot"
category_slug: "game-console-boot"
---

Batocera boots to the menu but the controller does nothing: no cursor movement, no button presses, no player assignment. When **batocera controller not detected** appears at the menu, the pad is usually physically fine and the fault sits one layer up, in USB enumeration, kernel driver binding, or EmulationStation's input configuration, so confirm which layer is failing before changing anything.

![A mini PC, controller, and monitor running a Batocera game](/images/service-detail-960.webp "Batocera x86 PC and television test setup")

## Quick triage: match the symptom to the layer

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Pad LED stays dark, no charging light | Cable, port, or power delivery | Swap cable and port, test on another computer |
| LED lights up but nothing moves in the menu | Kernel sees the device, EmulationStation has no mapping | `lsusb` and `dmesg` in SSH |
| Pad works in a game but not in the menu | EmulationStation input profile missing or wrong | `/userdata/system/configs/emulationstation/es_input.cfg` |
| Second controller ignored while the first works | Player assignment or port order | Controller settings in the EmulationStation menu |
| Input works, then drops after a few seconds | Power management, hub, or Bluetooth pairing | `dmesg` output after the drop |

## Confirm the controller reaches the system

Before touching configuration, establish whether Batocera's kernel sees the device at all. Connect by SSH (Batocera ships with SSH enabled on the default network; the credentials are `root` and `linux`).

```bash
lsusb
ls /dev/input/
dmesg | tail -n 40
```

`lsusb` lists USB devices by vendor and product ID. If your pad is absent, the problem is below the software layer: try a different cable (many USB-C cables are charge-only), a different port, and a port directly on the machine rather than through a hub. If it appears in `lsusb` but no new `event*` node appears under `/dev/input/`, the kernel has enumerated the device without binding an input driver, which usually means an unusual or very new controller.

`dmesg` is the fastest way to see what happened at plug-in. Look for lines mentioning `usb`, `hid`, `xpad`, `sony`, or `input`. A device that enumerates and then disconnects repeatedly points to power or cable problems, not configuration.

For Bluetooth pads, check the pairing state instead:

```bash
bluetoothctl
devices
info <MAC-ADDRESS>
```

A pad that shows as paired but not connected needs to be re-paired after the controller is put back into pairing mode; many pads only stay discoverable for a short window.

## Check whether EmulationStation has a mapping

If the kernel sees the pad and `/dev/input/event*` nodes exist, the remaining suspect is EmulationStation's input configuration. The relevant files live under `/userdata/system/configs/emulationstation/`:

```bash
ls -l /userdata/system/configs/emulationstation/
cat /userdata/system/configs/emulationstation/es_input.cfg
```

`es_input.cfg` holds the button and axis mappings keyed by device GUID. If your controller's GUID is missing, EmulationStation will not respond to it even though the kernel does. The GUID is visible in `dmesg` or in the EmulationStation log:

```bash
tail -n 60 /userdata/system/logs/es_launch_stdout.log
```

Search that log for lines about input devices and GUIDs. A missing or malformed entry here is the single most common cause of a pad that lights up but does nothing at the menu.

## Repair steps and verification

Work in this order and stop as soon as input returns.

1. **Re-seat the hardware.** Use a known-good data cable and a direct port. Reboot the machine rather than hot-plugging repeatedly.
2. **Re-run the input wizard.** From the main menu open Controller Settings and start the configuration wizard. Hold a button when prompted; if the wizard never detects a press, the pad is not reaching EmulationStation and you should return to the `lsusb` check.
3. **Rebuild the mapping file.** If the wizard fails but the kernel sees the device, back up and remove the stale mapping so EmulationStation regenerates it:

```bash
cp /userdata/system/configs/emulationstation/es_input.cfg \
   /userdata/system/configs/emulationstation/es_input.cfg.bak
rm /userdata/system/configs/emulationstation/es_input.cfg
reboot
```

4. **Assign players for multiple pads.** With two or more controllers, open Controller Settings and confirm each pad is bound to a distinct player slot. Pads plugged in after boot may need a manual assignment; unplugging and replugging in the desired order is the simplest reset.

**Verification pass condition:** after a reboot, the pad moves the menu cursor, confirms a selection, and opens a game with working input, and the second pad (if present) controls player two. If the cursor moves but buttons do not register, the mapping is partial and the wizard should be re-run.

**Rollback:** restore the backup and reboot:

```bash
cp /userdata/system/configs/emulationstation/es_input.cfg.bak \
   /userdata/system/configs/emulationstation/es_input.cfg
reboot
```

If the machine will not boot at all after a change, see [Batocera USB Boot Fails: Check the Image, Mode, and Drive](/guides/batocera-pc-setup/) for the boot-layer checks, and [Batocera Black Screen After Boot: Isolate the Display Handoff](/guides/batocera-pc-setup-batocera-black-screen-after-boot-1794659368-2/) if the display rather than input is the failure.

## FAQ

### Why does my controller work in games but not in the Batocera menu?

The menu and the emulators read input through different paths. EmulationStation uses `es_input.cfg`, while emulators use their own configuration. A pad can be mapped inside RetroArch and still be absent from the menu if its GUID is missing from `es_input.cfg`. Re-run the input wizard to regenerate the entry.

### How do I get two controllers working at the same time?

Both pads must appear in `lsusb` and both must have mappings in `es_input.cfg`. Then open Controller Settings and assign each to a separate player slot. If the second pad is ignored, unplug both, plug the first in, wait for it to register, then plug the second in.

### My controller disconnects after a few seconds. What should I check?

Run `dmesg | tail -n 40` immediately after the drop. Repeated enumerate/disconnect cycles usually indicate a charge-only cable, an underpowered USB hub, or a Bluetooth pad losing its pairing. Test with a direct port and a data cable before changing any configuration.

### Can I fix this without SSH?

Yes for most cases: use the Controller Settings wizard from the menu and reboot. SSH is only needed to inspect `lsusb`, `dmesg`, and the mapping file when the wizard cannot detect the pad. For machines with unusual hardware or multiple input devices, the [diagnostic kit](/diagnostic-kit/) collects the relevant logs in one pass, and you can [request a review](/#consult) if the logs are inconclusive.
