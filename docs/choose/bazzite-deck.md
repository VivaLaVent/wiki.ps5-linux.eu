---
title: PS5 Bazzite Deck
sidebar_label: PS5 Bazzite Deck
sidebar_position: 1
description: "The recommended image: Bazzite in Steam Deck mode for the PS5. What works, what you need, and how to download it."
hardware: [original, slim, pro]
applies_to: bazzite-deck
---

# PS5 Bazzite Deck

[Bazzite](https://bazzite.gg) in Steam Deck mode for the PS5. It starts in **Game Mode** (the Steam Deck interface) with the KDE desktop one click away, runs from a USB drive or the M.2 slot, and is started by the Linux loader. The PS5 itself isn't changed: restart or power off, and it starts its own system.

- **Download:** [releases](https://github.com/VivaLaVent/ps5-bazzite-deck/releases)
- **Help:** [Discord](https://discord.gg/ps5linux), channel `#bazzite-problems`
- **Donate:** [Ko-fi](https://ko-fi.com/vivalavent)

:::tip[Which version?]
Use the release marked **Latest**; **Pre-release** builds are for testing. `sudo bootc rollback` undoes an update.
:::

## Built with bootc

The whole system is one image, built by GitHub Actions like Bazzite itself.

- Updates download in the background and apply at the next start; a power cut can't leave a half-installed system.
- The previous version stays on the drive: `sudo bootc rollback` ([Rolling back](/updating/bootc#rolling-back)). From v3.4.10 the console goes back by itself after two starts in a row that end in the emergency shell.
- Games, settings and files are kept.
- SELinux and composefs as on Bazzite, from v3.4.7. The first start after updating to it takes a minute or two longer: it labels the drive's files for SELinux once.

Start it with **bazzite-bootc-loader** from the same release ([Which loader](/getting-started/loader#which-loader)); it starts other images too.

## What works on your console

It depends on the HDMI chip, the Wi-Fi/Bluetooth chip and the model; `ps5-report` shows all three ([Hardware status](/getting-started/hardware#console-models-and-chips)).

**By HDMI chip:**

| Feature | FLAVA3 (most consoles) | VERDE (some later models) |
| --- | :---: | :---: |
| 1080p, 1440p and 4K at 60 Hz; 1080p at 120 Hz | ✅ | ✅ |
| 1440p at 100 and 120 Hz; 1080p at 100 Hz | ✅ | ✅ |
| Other modes the display lists (144 or 165 Hz, ultrawide) | ✅ | 1440p only, from v3.4.7 |
| 4K at 120 Hz (HDMI 2.1 TV and cable) | ✅ | ✅ from v3.0 |
| HDR (1080p60, 4K60; VERDE also 1440p120 and 4K120) | ✅ | ✅ from v3.0 |
| VRR (HDMI VRR or FreeSync) | ✅ | ❌ |

On VERDE, HDR and 4K at 120 Hz are new in v3.0; [HDR](/troubleshooting/display#hdr) has the off switch.

It starts at the display's own resolution at 60 Hz; choose another under Game Mode → Settings → Display ([Display](/troubleshooting/display#supported-resolutions)).

**By Wi-Fi/Bluetooth chip:**

| Feature | IW620 | MediaTek (Slim) | MediaTek (Pro) |
| --- | :---: | :---: | :---: |
| One DualSense for the PS5 and Linux ([DualSense](/post-install/dualsense-bazzite-deck)) | shared pairing | shared pairing | own Linux pairing |
| Wi-Fi after a warm reboot (`ps5-warm-reboot on`) | ⚠️ | ✅ | ✅ |

IW620: if Wi-Fi is missing after a warm reboot, power off and start with the loader.

**PS5 Pro:** all 60 compute units, with the Pro's own GPU firmware, which the loader dumps on most system software versions ([PS5 Pro](/troubleshooting/ps5-pro)).

**Controllers, wheels and streaming:** every out-of-tree driver Bazzite has, built for the PS5 kernel (from v3.4.7; the first ones from v2.16):

| Device | Driver |
| --- | --- |
| Xbox Wireless Adapter | xone (controllers on a cable keep the kernel's driver) |
| Xbox controllers over Bluetooth | the kernel's own, as on Bazzite (xpadneo up to v3.4.6) |
| Racing wheels with force feedback | Logitech (new-lg4ff; TrueForce on the G923, G PRO and RS50), Thrustmaster (hid-tmff2, T150/TMX), Fanatec, HORI Truck Control System |
| GameCube controller adapter | gcadapter-oc |
| OBS virtual camera | v4l2loopback |
| Razer devices | openrazer |
| Virtual CD drives, DisplayLink, Looking Glass, capture cards, laptop and handheld drivers | vhba, evdi, kvmfr, sc0710, system76, ayaneo-platform and the rest of Bazzite's set; most of them never find their hardware on a PS5 |

## What you need for this image

- An original PS5, Slim or Pro on a [supported firmware](/getting-started/prerequisites#firmware), and [bazzite-bootc-loader](/getting-started/loader#which-loader).
- etaHEN and kstuff off: with the Linux loader they cause freezes.
- A USB drive of 64 GB or more; an external SSD is much faster than a stick.
- A PC to flash the image. A USB keyboard helps with the first setup.
- The [PS5 settings](/installation/booting#required-ps5-settings): USB power in rest mode **Always**, HDMI Device Link **off**.

## Download and extract

1. Download the `ps5-bazzite-deck-bootc-vX.Y.img.7z.00*` files, the `.sha256` file and `bazzite-bootc-loader-vX.Y.elf` from the [release marked Latest](https://github.com/VivaLaVent/ps5-bazzite-deck/releases/latest) into one folder.
2. Check them: `sha256sum -c --ignore-missing <file>.img.sha256` on Linux, or `Get-FileHash <file> -Algorithm SHA256` per volume on Windows.
3. Extract the `.001` file with [7-Zip](https://7-zip.org) (Windows), Keka (macOS) or `7z x` (Linux). The `.img` is what you flash.

Already installed? `sudo bootc upgrade` ([Updating](/updating/bootc#updating)).

## Next steps

[Flash the image](/installation/flash), then start Linux.
