---
title: PS5 Pro
sidebar_position: 4
description: "What the PS5 Pro needs beyond the base PS5 under Linux: its Viola GPU firmware, the GPU and Vulkan drivers, what not to enable, and its problems."
hardware: [pro]
applies_to: all
---

# PS5 Pro

The Pro has its own GPU ("Viola", 60 compute units) and a MediaTek MT7925 Wi-Fi/Bluetooth chip; the rest works as on the base PS5. Bluetooth is on [Bluetooth](/troubleshooting/bluetooth#mediatek-on-the-pro).

## Quick answers {#other-problems-on-the-pro}

| Problem | Do this |
| --- | --- |
| 36 compute units instead of 60 | PS5 Bazzite Deck from v2.13: start with the loader from the same release. Other images: after every update, start Linux **twice**. Still 36: your loader doesn't dump the firmware for your system software, see [GPU firmware](#gpu-firmware) |
| No Bluetooth on PS5 Bazzite Deck since v3.5.17 | Update to v3.5.19 or later; see [Bluetooth](/troubleshooting/bluetooth#bluetooth-problems) |
| Black screen in a game, SSH still works (`ring gfx_0.0.0 timeout`, `GPU Recovery Failed`) | A GPU fault isn't recovered on a Pro: [restart over SSH](#starting-linux-fails-on-the-pro). On PS5 Bazzite Deck v2.1.6 to v2.5.1, update |
| Orange light, then the PS5 OS starts instead of Linux | Rest mode was refused, see [Error messages](/troubleshooting/error-messages#rest-mode-error-back-to-the-ps5-login-screen) |
| Game crashes after a long session | Less VRAM: 5 GB, see [VRAM](/troubleshooting/gpu#vram) |
| Log floods with `mp1fw_sendmsg: Error : busy` | An old kernel's CPU clock driver: update |
| CPU clock | From v3.0 the console's own boost to 3.5 GHz is on. It adds heat; `ps5-perf pro-boost off` goes back to 3.2 GHz (on v2.16.2 it is off: `ps5-perf pro-boost on`) |

## GPU firmware {#gpu-firmware}

The Pro's GPU needs eight `viola_*.bin` files, which the loader dumps from the PS5 OS at every start. Only a loader that knows your system software does:

| Pro firmware | Official loader before 28 November, bazzite-bootc-loader up to v2.5.1 | Official loader (`main`), soniciso1's loader, bazzite-bootc-loader from v2.6.1 |
| --- | --- | --- |
| 11.00, 11.20, 11.40 | No | Yes |
| 11.60 | Yes | Yes |
| 12.00, 12.02, 12.40, 12.70 | No | Yes |
| 12.20 | No | Only bazzite-bootc-loader v3.4.5 worked on the one console that tried. Its later versions and the official v2.6 stay on a [blinking blue light](#pro-1220) |
| 12.60 | No | No |
| 13.00 | Yes (since 14 November) | bazzite-bootc-loader from v2.16 |
| 13.20, 13.60 | Yes | Yes |
| 13.40, 13.42 | No | Yes |

Check:

```bash
sudo dmesg | grep -i -e viola -e active_cu_number
```

## Blinking blue light on 12.20 {#pro-1220}

On a Pro with system software 12.20 the console goes to rest, and after you press the power button the light keeps blinking blue without a picture. That happened with the official loader v2.6 and with bazzite-bootc-loader v3.4.11, v3.5.8, v3.5.21, v3.5.23 and v3.5.24.

Use the loader of PS5 Bazzite Deck [v3.4.5](https://github.com/VivaLaVent/ps5-bazzite-deck/releases/tag/v3.4.5) instead. It starts newer versions of the image too: v3.5.24 ran with all 60 compute units and without freezes. With `ps5_autoloader`, give the file a name of its own, such as `loader-v3.4.5.elf`, and put that name in `autoload.txt`, or Linux replaces it with the newest one.

`using Viola firmware` and `active_cu_number 60` mean it is in use; 36 means the Pro runs as a base PS5.

- **PS5 Bazzite Deck from v2.13:** bazzite-bootc-loader puts the files into the initrd as it starts Linux. The GPU has them from the first start, after an update too, without a USB drive too, and after a warm reboot.
- **Other images, and PS5 Bazzite Deck up to v2.12.1:** Linux adds the files to the initrd for the next start (the `linux-ps5` package with `ps5-stage-gpu-firmware.service`). After every update, start twice: the update replaces the initrd, the first start puts the firmware back in, the second runs on it.

## Restart after a GPU fault {#starting-linux-fails-on-the-pro}

After `GPU Recovery Failed`, the screen stays black and `sudo reboot` can hang. Holding the power button risks the filesystem; over SSH:

```bash
sudo sync; echo s | sudo tee /proc/sysrq-trigger; echo u | sudo tee /proc/sysrq-trigger; echo b | sudo tee /proc/sysrq-trigger
```

To have the fault looked at, save the coredump first, see [GPU](/troubleshooting/gpu#limits).

## Vulkan driver {#radv}

PS5 Bazzite Deck's RADV (from v2.6.1, bootc) uses the Pro's int8 matrix instructions and its compute queue ([Borchev's patch](https://github.com/Borchev/mesa_viola_support)). Per game, in the launch options:

| Option | Effect |
| --- | --- |
| `RADV_VIOLA_ML=0 %command%` | The stock int8 code instead of the matrix instructions |
| `AMD_VIOLA_COMPUTE_QUEUE=0 %command%` | Hides the compute queue again |

FSR4's INT8 model under Proton needs OptiScaler; its launch options are in the patch's README.

## Driver parameters {#gpu-driver}

| Parameter | Effect |
| --- | --- |
| `ps5_gpufreq.temp_limit=<50-95>` | Where the GPU clock (500 to 2,350 MHz) starts to drop; 85 °C by default |
| `amdgpu.ps5_viola_fw=0` | Forces the base PS5's firmware |
| `amdgpu.ps5_smu=0` | No GPU clock and temperature reporting. Gone from PS5 Bazzite Deck in v3.6 |
| `mp1.ps5_bapm_set=<0-3>` | rmuxnet's kernel only |

Confirmed on several Pros: 60 CUs, 4K120, the fan driver and the clock governor. Still open: the GPU clock reads `0 MHz` at idle. `Error finding interconnect paths: -95` in the log is harmless.

## Not on a Pro

- **`amdgpu.ps5_cu_unlock`:** all 60 units are already on.
