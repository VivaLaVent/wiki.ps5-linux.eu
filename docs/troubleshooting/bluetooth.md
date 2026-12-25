---
title: Bluetooth and DualSense
sidebar_label: Bluetooth
sidebar_position: 7
description: "The PS5's Bluetooth chips under Linux, the Linux-only address, and fixes for controllers that don't pair, reconnect or stay connected."
hardware: [original, slim, pro]
applies_to: all
---

# Bluetooth and DualSense

Fixes for controllers that don't pair, connect or stay connected. Pairing itself is on [DualSense controller](/post-install/dualsense).

## Quick answers {#bluetooth-problems}

| Problem | Do this |
| --- | --- |
| DualSense over Bluetooth: late or ghost inputs in Proton games | Bazzite Portal → Troubleshoot → switch **InputPlumber** off |
| The controller woke the console and shows as connected, but nothing reacts | Bluetooth refused it while Linux was still waking up. Turn the controller off (hold PS for 10 seconds) and press PS again. Update to v3.5.20: it keeps the desktop from opening a second connection, and disconnects a controller that stays silent after a wake |
| No adapter | `bluetoothctl show` should list a controller with `Powered: yes`. After a warm reboot: power off and start with the loader |
| Slim on v3.5.17 to v3.5.19: the controller connects, then nothing reacts; or devices can't be found or paired | `sudo rpm-ostree kargs --append=btusb.ps5_page_scan=0`, then restart ([#265](https://github.com/VivaLaVent/ps5-bazzite-deck/issues/265)). Those versions listen for controllers nearly all the time, which leaves this chip no air time for a connected one. Fixed in v3.5.20 |
| Original PS5: Bluetooth trouble that started with v3.5.17 to v3.5.19 | Update to v3.5.20 or later. That brought it back on the console that reported it ([#265](https://github.com/VivaLaVent/ps5-bazzite-deck/issues/265)) |
| Paired controllers are missing after you went back to v3.4.6 or older and returned (`Permission denied` in `journalctl -b -u bluetooth`) | Files written by the old version have no SELinux label. `sudo rm /var/lib/ps5-bazzite-deck/selinux-labeled-2`, power off, start with the loader. That start takes a minute or two longer. From v3.5.22 this happens by itself |
| PS5 Pro: no Bluetooth since v3.5.17 | Update to v3.5.19 or later, which starts the Pro's chip the way v3.5.16 did (not confirmed on a Pro yet). Still none: `sudo bootc rollback`, power off, start with the loader, and report it with `ps5-report` from the start without Bluetooth |
| Controller paired in the PS5 OS doesn't connect, or `Refusing connection … unknown device` repeats | [Controller refused in a loop](#controller-refused-in-a-loop) |
| Slim: pairs but doesn't connect, or drops after seconds | Linux-only address off (the default from v2.8.1): `ps5-bt-address off`, power off, start with the loader, pair again |
| Original PS5: the settings find no new devices | An old kernel quirk; update PS5 Bazzite Deck |
| Adapter disappears after a while | The chip went into USB power saving. PS5 Bazzite Deck prevents it; elsewhere, a udev rule that sets `power/control` to `on` for the chip (`1286:2059`, `0e8d:3603`, `0e8d:3605`) and the USB controller (`104d:9108`) |
| Gone after a warm reboot (IW620) | Reload `btusb`; if that fails, power off and start with the loader. See [warm reboots](#iw620-the-linux-only-address-and-warm-reboots) |
| No `hci0`, `Host halt failed, -110` in `dmesg` | The USB controller didn't start: update the kernel |
| An extra `hciN` with address `00:00:00:00:00:00` | The [fix script](/post-install/package-repository#fix-scripts-for-older-images) turns it off |
| Pairs once, doesn't reconnect after a restart | [Reconnect](#dualsense-pairs-once-but-wont-reconnect) |
| Pairing fails or needs repeating | `JustWorksRepairing = always` and `PairableTimeout = 0` in `/etc/bluetooth/main.conf`, and load `hidp` at boot. PS5 Bazzite Deck sets these |

## Which chip {#the-three-chips}

| Chip | USB ID | Consoles | Status |
| --- | --- | --- | --- |
| Marvell IW620 | `1286:2059` | Original PS5, some Slims | ✅ Working with the quirks below |
| MediaTek MT7961 | `0e8d:3603` | Most Slims | ✅ Working with the endpoint fix below |
| MediaTek MT7925 | `0e8d:3605` | PS5 Pro | ✅ Working from a cold boot with the Pro patch below |

```bash
lsusb | grep -i -e 1286:2059 -e 0e8d:3603 -e 0e8d:3605
```

Each needs kernel fixes, which PS5 Bazzite Deck carries in its [`kernel/patches/`](https://github.com/VivaLaVent/ps5-bazzite-deck/tree/main/kernel/patches):

- <a id="iw620-marvell"></a>**IW620:** legacy LE commands for scanning, connecting and advertising; the repeated link key request answered; private addresses resolved by the host. Up to v3.4.5, `btusb.ps5_iw620_linkkey=0` and `btusb.ps5_iw620_le=0` turned the last two off.
- <a id="mediatek-on-the-slim"></a>**MediaTek on the Slim:** ACL data on the second bulk OUT endpoint (`btusb.ps5_tx_ep` overrides it).
- <a id="mediatek-on-the-pro"></a>**MediaTek on the Pro:** only interface 3 is used, ACL on endpoint `0x0d`, and the first reset is retried after a cold boot.

## One DualSense for the PS5 and Linux {#one-dualsense-for-the-ps5-and-linux}

The two setups and their steps are on [DualSense: PS5 Bazzite Deck](/post-install/dualsense-bazzite-deck). `ps5-bt-address status` shows which is on.

### Controller refused in a loop {#controller-refused-in-a-loop}

`Refusing connection … unknown device` repeats: Linux has the PS5 OS's address but not its pairing. Either:

- **Share the pairing:** start Linux with bazzite-bootc-loader v2.9 or newer on PS5 Bazzite Deck v2.9 or newer, see [Shared pairing](/post-install/dualsense-bazzite-deck#shared-pairing).
- **PS5 Pro, or Linux's own address:** `ps5-bt-address on` (PS5 Pro only from v3.0), power off, start with the loader, and pair the controller in Game Mode on another profile, see [Linux-only address](/post-install/dualsense-bazzite-deck#linux-only-address).

### Is the Linux-only address applied?

With it applied, the second character of the address differs from the PS5's (`9C:…` becomes `9E:…`):

```bash
cat /sys/class/bluetooth/hci0/address
journalctl -u ps5-bt-addr -b --no-pager | tail -5   # why it wasn't applied
sudo systemctl restart ps5-bt-addr; sleep 3; cat /sys/class/bluetooth/hci0/address
```

`ps5-report` shows it on its Bluetooth line.

### IW620: the Linux-only address and warm reboots {#iw620-the-linux-only-address-and-warm-reboots}

No fix: the chip doesn't survive a warm reboot with the changed address. On PS5 Bazzite Deck v2.16.2 and older, restarts went through the PS5 OS while the address was on; from v3.0 the original PS5 has no Linux-only address, so this no longer happens.

## Reconnect after a restart {#dualsense-pairs-once-but-wont-reconnect}

On images where the adapter doesn't accept incoming connections (PS5 Bazzite Deck does this itself):

```ini title="/etc/systemd/system/bt-connectable.service"
[Unit]
Description=Make Bluetooth adapter accept incoming connections (DualSense reconnect)
After=bluetooth.service
Requires=bluetooth.service

[Service]
Type=oneshot
ExecStartPre=/usr/bin/sleep 2
ExecStart=/usr/bin/btmgmt connectable on
RemainAfterExit=yes

[Install]
WantedBy=bluetooth.target
```

```text title="/etc/modules-load.d/dualsense.conf"
hidp
hid_playstation
```

```bash
sudo systemctl enable --now bluetooth && sudo systemctl enable bt-connectable
```

## Arch and CachyOS on the IW620: fix script

Applies power, TLP and BlueZ settings and installs Blueman. Marvell consoles only; read [the script](pathname:///scripts/bluetooth/blfix.sh) first:

```bash
curl -sSL https://wiki.ps5-linux.eu/scripts/bluetooth/blfix.sh | sudo bash
```

Then pair in Blueman (hold **PS + Create** until the light flashes fast) and check that the **Audio** and **Input** profiles are on. If it doesn't reconnect after a restart: remove it in Blueman and pair again, or set up [Reconnect](#dualsense-pairs-once-but-wont-reconnect).
