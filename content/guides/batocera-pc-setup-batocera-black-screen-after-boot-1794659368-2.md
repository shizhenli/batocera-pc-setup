---
title: "Batocera Black Screen After Boot: Find Where Video Handoff Fails"
description: "Trace where Batocera loses video after boot: check display output, resolution, EDID, and logs, then repair and roll back safely."
seo_title: "Batocera Black Screen After Boot: Diagnose Video Handoff"
seo_description: "Trace where Batocera loses video after boot: check display output, resolution, EDID, and logs, then repair and roll back safely."
keywords:
  - "batocera black screen after boot"
date: "2026-11-15T18:34:54+08:00"
publishDate: "2026-11-15T18:34:54+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "Game Console Boot"
category_slug: "game-console-boot"
---

A **batocera black screen after boot** usually means the system is running but the video handoff failed — the kernel or EmulationStation switched modes, and your display never received a signal it could lock onto. The most common root cause is a resolution or refresh-rate mismatch negotiated at boot, often combined with the wrong HDMI port, a KMS driver issue, or a stale config override left from an earlier setup.

## Quick triage: match the signal to the cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Backlight on, no image, no sound | Display mode out of range or wrong HDMI port | Try another HDMI/DP port and a different cable |
| Boot logo shows, then screen goes black | EmulationStation resolution switch failing | Check `videoMode` in `batocera.conf` |
| Black screen with a blinking cursor | Kernel booted, no display manager output | Read `/var/log/Xorg.0.log` or `dmesg` |
| Works on one TV, black on another | EDID/refresh-rate negotiation | Test with a known-good 1080p60 display |
| Black screen only after a config change | Bad override in `batocera.conf` or `custom.sh` | Restore the previous config backup |

## Confirm the machine is actually booting

Before changing video settings, prove the system is alive. Connect a USB keyboard and press Caps Lock — if the LED toggles, the OS is running. You can also ping the machine from another computer on the same network, or open `http://batocera.local` in a browser. If the web UI responds, the problem is purely display output, not a failed boot.

If you have SSH enabled (default user `root`, password `linux`), log in and gather evidence:

```bash
ssh root@batocera.local

# Kernel and display driver messages
dmesg | grep -iE 'drm|hdmi|edid|amdgpu|i915|nouveau'

# Current output state
cat /sys/class/drm/card0-*/status
cat /sys/class/drm/card0-*/modes | head

# Batocera video settings in effect
grep -iE 'videoMode|videomode|resolution' /userdata/system/batocera.conf

# Recent boot log
tail -n 100 /var/log/messages
```

A `connected` status with an empty `modes` list points to an EDID problem. A `disconnected` status on the port you are using means the cable or port is wrong.

## Check the display handoff path

Batocera hands video through several stages: firmware, kernel DRM/KMS, then EmulationStation. A black screen can occur at any of them.

1. **Firmware stage.** On x86, enter BIOS/UEFI and confirm the primary display is set to the port you are using. Disable any "fast boot" or "CSM" option that skips display initialization.
2. **Kernel stage.** Watch the screen during boot. If you see the Batocera splash then lose it, the kernel loaded but the mode switch failed. If you never see anything, the kernel may not be driving the GPU.
3. **EmulationStation stage.** If the splash appears and then the screen blanks, EmulationStation is requesting a mode your display rejects.

To force a safe mode, edit `/userdata/system/batocera.conf` over SSH and set an explicit, conservative mode:

```ini
videoMode=1920x1080.60
```

Save, then reboot with `reboot`. If the screen returns, the original mode was out of range.

## Repair steps and verification

Work through these in order, rebooting after each change so you can attribute the fix.

- **Set a known-good resolution.** Use `1920x1080.60` first. Avoid 4K or high refresh rates until the display is stable.
- **Match the port.** Move the cable to the primary HDMI or DisplayPort output listed in your BIOS.
- **Disable GPU-specific quirks.** If you added `amdgpu.dc=0` or similar kernel parameters in `/userdata/system/configs/batocera-boot.conf`, remove them temporarily.
- **Clear stale overrides.** Check `/userdata/system/configs/emulationstation/es_settings.cfg` for a forced resolution and delete the line if present.
- **Update or roll back the image.** A driver regression can cause this; reflash a known-good Batocera version if the issue appeared after an update.

**Verification pass condition:** after a reboot, the Batocera menu appears on the target display at the configured resolution, the web UI still responds, and `cat /sys/class/drm/card0-*/status` reports `connected` with a non-empty mode list. If all three hold, the handoff is fixed.

## Backup and rollback

Before editing any config, copy it:

```bash
cp /userdata/system/batocera.conf /userdata/system/batocera.conf.bak
cp /userdata/system/configs/emulationstation/es_settings.cfg /userdata/system/configs/emulationstation/es_settings.cfg.bak
```

To roll back, restore the `.bak` files and reboot. If the system will not boot at all, mount the Batocera USB or drive from another computer and replace the files manually. Keep a second known-good USB image on hand — if you are unsure whether the problem is the image or the drive, review [Batocera USB Boot Fails: Check the Image, Mode, and Drive](/guides/batocera-pc-setup/) before reflashing.

If the menu appears but input is dead, that is a separate fault covered in [Batocera Controller Not Detected: Fix No Input at the Menu](/guides/batocera-pc-setup-batocera-controller-not-detected-1794645620-1/).

![A mini PC, controller, and monitor running a Batocera game](/images/service-detail-960.webp "Batocera x86 PC and television test setup")

## FAQ

### Why does Batocera show a black screen only on my TV but work on a monitor?

TVs often advertise EDID modes the GPU cannot drive reliably, especially at 4K or 120 Hz. Force `videoMode=1920x1080.60` in `batocera.conf` and test again. If the monitor works and the TV does not, the TV's EDID is the variable.

### Can a black screen after boot be caused by the HDMI cable?

Yes. A marginal cable can pass the boot splash at a low resolution and fail when the mode switches to 1080p or higher. Swap in a cable known to work at your target resolution before changing software settings.

### How do I recover if I cannot see anything and SSH is disabled?

Boot from a second Batocera USB or mount the drive on another computer, then edit or restore `/userdata/system/batocera.conf`. Removing the `videoMode` line returns the system to auto-detection.

### Does a black screen mean the image is corrupted?

Not usually. A corrupted image typically fails earlier, during boot, and often shows errors or a kernel panic. A black screen after the splash is more often a display handoff or config issue.

## When to escalate

If you have tried a known-good cable, a 1080p60 mode, a different port, and a config rollback, and the display still stays black, the fault may be hardware or a driver regression specific to your GPU. For multi-machine or lab setups, the [diagnostic kit](/diagnostic-kit/) provides structured capture steps. For hands-on help with an unusual configuration, you can [request a consultation](/#consult).
