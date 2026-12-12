---
title: Get a PS5 Linux loader
sidebar_label: Get a Linux loader
sidebar_position: 5
description: Which Linux loader to use on the PS5, where to download it, and what it does on the Slim and the Pro.
hardware: [original, slim, pro]
applies_to: all
---

# Get a PS5 Linux loader

The Linux loader is the payload that boots Linux after the jailbreak. It supports the firmware versions listed under [Firmware](/getting-started/prerequisites#firmware).

## Which loader {#which-loader}

All three start Linux from the USB drive the same way: they read `bzImage`, `initrd.img`, `cmdline.txt` and `vram.txt` from its FAT32 partition. They differ in the firmware versions they support and in whether they dump the PS5 Pro's GPU firmware.

| Loader | What it is | Pick it when |
| --- | --- | --- |
| **bazzite-bootc-loader**, on every [PS5 Bazzite Deck release](https://github.com/VivaLaVent/ps5-bazzite-deck/releases) | From v3.4.11: the official loader, built for each release, plus `path-override.txt` for `cmdline.txt` and `vram.txt` (used for a [manual rollback](/updating/bootc#rolling-back)). From v2.13 it also hands Linux what it dumps (the Pro's GPU firmware, the Wi-Fi firmware, the PS5's Bluetooth pairings) in the initrd, so they arrive on the first start, also without a USB drive. From v2.6.1 to v3.4.10 it was built from soniciso1's loader below, up to v2.5.1 from the official loader. | You run PS5 Bazzite Deck. It starts every other image too. |
| [soniciso1/ps5-linux-loader](https://github.com/soniciso1/ps5-linux-loader/releases) | The official loader plus offsets for more firmware versions, including the Pro's GPU firmware dump on most Pro firmware versions, see [GPU firmware](/troubleshooting/ps5-pro#gpu-firmware). | Any other image. On a PS5 Pro, not a build from `2b6c410` or newer, see the warning below. |
| [rmuxwashere/ps5-linux-loader](https://github.com/rmuxwashere/ps5-linux-loader/releases) | An earlier fork of the official loader; its fixes have gone upstream. It doesn't dump the Pro's GPU firmware. | Only if a newer loader doesn't start on your console. |

Download the `.elf` and its `.sha256` file. For PS5 Bazzite Deck, take `bazzite-bootc-loader-vX.Y.elf` from the same release as your image.

:::warning[bazzite-bootc-loader v3.4.7, v3.4.8 and v3.4.9]
These three were built from a newer commit of soniciso1's loader (`2b6c410`, where its `main` branch is now) that gives the PS5 Pro's DDR5 to Linux as extra RAM. The console keeps using that memory: files were corrupted on a Pro on 13.60, and a Slim on 11.20 didn't start. Replace it with the loader of v3.4.10 or newer, then run `sudo ostree fsck` and verify your games in Steam. v3.4.10 has the loader of v3.4.6 again; from v3.4.11 it is built from the official loader, which keeps that memory reserved.
:::

:::warning[bazzite-bootc-loader v3.4.11 to v3.5.1 on a PS5 Slim]
On a PS5 Slim on 10.01 this loader doesn't start Linux: after rest mode the light stays blue ([#151](https://github.com/VivaLaVent/ps5-bazzite-deck/issues/151)). The one from the [v3.4.5 release](https://github.com/VivaLaVent/ps5-bazzite-deck/releases/tag/v3.4.5) does, and starts every newer version. In a `ps5_autoloader` folder, rename it to `loader-v3.4.5.elf` and put that name in `autoload.txt`: each start of Linux replaces a file named `bazzite-bootc-loader...` there with the release's own.
:::

:::tip[PS5 Pro]
Without the GPU firmware dump, the Pro runs as a base PS5 with 36 compute units instead of 60. The dump depends on the Pro's firmware version, see [PS5 Pro](/troubleshooting/ps5-pro#gpu-firmware).
:::

## Next steps

**[Choose your image](/getting-started/which-image)**.
