---
title: "DualSense: PS5 Bazzite Deck"
sidebar_label: DualSense
sidebar_position: 1
description: "On PS5 Bazzite Deck, one DualSense for the PS5 OS and Linux: the shared pairing through the loader from v2.9, or a Linux-only Bluetooth address."
hardware: [original, slim, pro]
applies_to: bazzite-deck
---

# DualSense: PS5 Bazzite Deck

**Pair in Game Mode**, not in the desktop: the desktop's Bluetooth settings don't complete the pairing with a DualSense.

PS5 Bazzite Deck has two ways to use one controller in both the PS5 OS and Linux. `ps5-bt-address status` shows which one is on.

| | Shared pairing (address **off**) | Linux-only address (address **on**) |
| --- | --- | --- |
| Default on | original PS5 and Slim (from v2.16.2) | PS5 Pro: the shared pairing doesn't connect there yet |
| Pairing | one, made in the PS5 OS; Linux gets it at every start through the loader | one in the PS5 OS and one in Linux, on two controller profiles |
| Needs | PS5 Bazzite Deck **v2.9** or newer and **bazzite-bootc-loader v2.9** or newer | a DualSense with profiles (its software 0630, PS5 system software 12.00) |
| Warm reboots on the IW620 | work | restarts go through the PS5 OS |

The setting is stored in the install's `/etc`: it stays through updates, but a reflash starts from the default again. Check it after one.

## Shared pairing {#shared-pairing}

The loader hands the PS5 OS's active pairings to Linux at every start, and `ps5-bt-import` adds them to Linux's Bluetooth settings before Bluetooth starts. The controller then connects in both systems without pairing again.

1. On an original PS5 or a Slim it's already set. On a Pro the shared pairing doesn't connect yet ([#73](https://github.com/VivaLaVent/ps5-bazzite-deck/issues/73)); use the Linux-only address there.
2. Start Linux with **bazzite-bootc-loader v2.9 or newer** (`bazzite-bootc-loader-v2.9.elf` and later, from the [releases](https://github.com/VivaLaVent/ps5-bazzite-deck/releases)).
3. Power off. In the PS5 OS, check that the controller connects; pair it there if not.
4. Start Linux with the loader and press the PS button: it connects.

Check it: `ps5-bt-address status` says **off**, and `journalctl -b -u ps5-bt-import -o cat` reports the pairings it brought over. If it says `no pairing export from the loader`, an older loader started Linux.

- **Pair in the PS5 OS, not in Linux.** A pairing made in Linux replaces the PS5 OS's, and the next start through the loader brings the PS5 OS's back.
- **A newly paired controller comes over at the next start through the loader.** A warm reboot keeps the pairings Linux already has.
- **Controllers paired in Linux while the address was on** stop connecting after the switch: pair them in the PS5 OS, then start Linux with the loader.
- **With the boot files on the console's own storage** (`ps5-m2-install --boot`): from v2.13 the loader hands the pairings to Linux in the initrd. Older loaders leave them where Linux can't read them.

## Linux-only address {#linux-only-address}

PS5 Pro only, from v3.0: a boot-time service ([`ps5-bt-pro-addr`](https://github.com/VivaLaVent/ps5-bazzite-deck/blob/main/image/system_files/usr/bin/ps5-bt-pro-addr)) gives Linux an address of its own, with its own pairing on a second controller profile. It is on by default on the Pro; `ps5-bt-address off` or `on` switches it, then power off and start with the loader. On v2.16.2 and older, the original PS5 and the Slim had it too.

1. Make sure the controller is paired with the PS5 OS on one profile.
2. In Linux, hold **PS + Square** (or another face button than the PS5's): the controller switches to that profile and blinks fast if it holds no pairing yet. If it doesn't blink fast, hold **PS + Create** until it does (on the PS5's profile, that would replace the PS5's pairing).
3. Pair it in Game Mode's Bluetooth settings.
4. From then on, hold **PS + the profile's button** for 2 to 3 seconds to switch: the PS5's profile in the PS5 OS, the Linux profile in Linux.

- `bluetoothctl` and the Bluetooth settings still show the original address; the chip and the DualSense use the new one (`ps5-bt-address status` shows it).
- In rest mode both profiles can wake the PS5; once it has started, only the PS5 profile connects.
- **IW620 (original PS5):** while the address is on, `sudo reboot` silently does a normal restart through the PS5 OS, even with `ps5-warm-reboot on`: the chip doesn't survive a warm reboot with the changed address. For warm reboots, use the shared pairing.
- With the address off and a loader older than v2.9, a controller paired in the PS5 OS reaches Linux with a key Linux doesn't have and is refused in a loop, see [Controller refused in a loop](/troubleshooting/bluetooth#controller-refused-in-a-loop).

How the address is set per chip, and the pitfalls found in testing, are on [Bluetooth](/troubleshooting/bluetooth#one-dualsense-for-the-ps5-and-linux).

## The touchpad also clicks the mouse in games {#touchpad-mouse}

In a game with its own DualSense support, a press of the touchpad can also arrive as a mouse click. From v3.6.2 you can switch that off:

```bash
sudo touch /etc/modprobe.d/ps5-mousedev.conf
```

Then restart. In Game Mode the touchpad is no longer a mouse by itself; a game that needs one can have it through Steam Input. In Desktop Mode it stays a mouse. To undo it, remove that file and restart.
