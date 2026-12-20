---
title: Storage and USB
sidebar_position: 9
description: Fixes for PS5 Linux USB drives that disconnect, aren't found at boot, don't boot from an enclosure, or show too little space.
hardware: [original, slim, pro]
applies_to: all
---

# Storage and USB

Problems with the drive Linux runs from. Which drives and ports to use is on [Drives and USB ports](/getting-started/drives).

## Quick answers

| Problem | Do this |
| --- | --- |
| The USB SSD disconnects, freezes or shows I/O errors | Turn UAS off for that drive, see [UAS](#uas) |
| "Root filesystem not found", or the start hangs | `rootwait rootdelay=60 usbcore.autosuspend=-1` in `cmdline.txt`, see [Slow to appear](#root) |
| Slow starts, long black screens during Steam updates | A hard drive or a SATA SSD in a cheap adapter: wait while its light shows activity, or move to a USB NVMe SSD or the [M.2 slot](/installation/m2-install) <a id="slow-drive"></a> |
| Emergency shell after holding the power button | Let the filesystem check finish. If it doesn't start: `sudo e2fsck -f /dev/sdX4` from a Linux PC (partition 4 is the root on a bootc install) |
| Linux won't start from an SSD in an enclosure | Another enclosure |
| Nothing on a rear USB port | Move the drive to the front USB-C port |
| The picture dies after a while and the drive is asleep | The enclosure's own idle timer: turn off screen blanking, or use another enclosure |
| Much less free space than the drive's size | `sudo resize2fs /dev/sda1` (your root partition) |
| Short freezes in games since v3.5.11, Linux on a USB drive | Keep that drive awake, see [Keep the drive awake](#awake) |

## Turn UAS off for one drive {#uas}

Many USB-C SSDs and enclosures have buggy UAS support. Find the drive's ID (`xxxx:yyyy`) with `lsusb` and add this to `cmdline.txt`:

```text title="cmdline.txt"
usb-storage.quirks=xxxx:yyyy:u
```

Two drives: `usb-storage.quirks=xxxx:yyyy:u,aaaa:bbbb:u`.

## A drive that is slow to appear {#root}

```text title="cmdline.txt"
rootwait rootdelay=60 usbcore.autosuspend=-1
```

It waits up to 60 seconds for the drive and keeps USB devices from going to sleep. PS5 Bazzite Deck's kernel has `usbcore.autosuspend=-1` as its default. From v3.5.11, devices on the APU's USB controllers sleep after 2 seconds anyway ([#200](https://github.com/VivaLaVent/ps5-bazzite-deck/pull/200)); if the drive you start from drops out since then, report it with `ps5-report`.

## Keep the drive you start from awake {#awake}

From v3.5.11 a drive on the usb-storage driver (`lsusb -t` shows `Driver=usb-storage`) and on the APU's USB controllers sleeps after 2 seconds idle, also the one Linux runs from. Waking it takes up to about 2 seconds, and the read that woke it waits that long. To keep only that drive awake, find its ID (`xxxx:yyyy`) with `lsusb` and create `/etc/udev/rules.d/99-zz-boot-disk-awake.rules` with:

```text title="/etc/udev/rules.d/99-zz-boot-disk-awake.rules"
ACTION=="add|bind|change", SUBSYSTEM=="usb", ENV{DEVTYPE}=="usb_device", ATTR{idVendor}=="xxxx", ATTR{idProduct}=="yyyy", TEST=="power/control", ATTR{power/control}="on"
ACTION=="add|change", SUBSYSTEM=="block", ENV{DEVTYPE}=="disk", KERNEL=="sd*", ATTRS{idVendor}=="xxxx", ATTRS{idProduct}=="yyyy", TEST=="device/power/control", ATTR{device/power/control}="on"
```

Then restart. Every other USB device keeps sleeping. The drive and its enclosure stay powered and run warmer. Delete the file to go back.

:::note[One measurement]
On an original PS5 with v3.5.12 on a USB NVMe drive, a Switch emulator froze for more than 400 ms in 25 ten-second stretches over 35 minutes (at worst 1.8 s) with the drive sleeping, and in none over 42 minutes with it awake ([#215](https://github.com/VivaLaVent/ps5-bazzite-deck/pull/215), measured by fitamix).
:::
