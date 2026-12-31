---
title: "Boot options: cmdline.txt and vram.txt"
sidebar_label: Boot options
sidebar_position: 4
description: How to edit the PS5's cmdline.txt and vram.txt on the PS5 or from a PC, and what the default line holds. The options themselves are listed per image.
hardware: [original, slim, pro]
applies_to: all
---

# Boot options: cmdline.txt and vram.txt

Two small files on the USB drive's FAT32 boot partition control how Linux starts: `cmdline.txt` holds the kernel parameters, `vram.txt` the GPU's dedicated memory. The default line and how to add an option differ per image:

- **[PS5 Bazzite Deck](/post-install/bazzite-boot-options)**: its default line and the bootc way to add options.
- **[Other images](/post-install/other-boot-options)**: the default line of the official images.

## Edit cmdline.txt {#edit-cmdlinetxt}

`cmdline.txt` must stay **one single line**. Add an option at the end with a space in front of it; delete it the same way.

- **On the PS5, in Linux:** the boot partition is mounted at `/boot/efi` on most images (on PS5 Bazzite Deck use [its own way](/post-install/bazzite-boot-options#edit)) and belongs to root, so a file manager can show it but not save to it. Open a terminal (on PS5 Bazzite Deck: Desktop Mode → **Konsole**); these commands find the partition by themselves:

  ```bash
  E=$(for d in /efi /boot/efi; do sudo test -f $d/cmdline.txt && echo $d && break; done)
  sudo cat $E/cmdline.txt                                                  # show
  sudo sed -i 's/[[:space:]]*$/ amdgpu.force_1080p=1/' $E/cmdline.txt      # add an option
  sudo sed -i 's/ *amdgpu\.force_1080p=1//' $E/cmdline.txt                 # remove it again
  ```

Changes take effect at the next start with the loader.

### From a PC {#edit-from-a-pc}

Plug the USB drive into a PC and edit `cmdline.txt` on its small FAT32 boot partition. On Linux, mount that partition and edit the file. On Windows, the partition gets no drive letter, and File Explorer refuses to open it even when it has one (on the bootc form it is an EFI system partition). Give it a letter with `diskpart`, then edit it with Notepad from the same administrator prompt.

:::warning[Windows offers to format the drive]
When you plug in a Linux drive, Windows may ask to format a disk it can't read. Always choose **Cancel**: formatting erases the Linux install.
:::

#### With diskpart and Notepad

1. **Open diskpart.** Start → type `cmd` → **Run as administrator**, then:

   ```text
   diskpart
   list disk
   ```

2. **Select the USB drive.** Find it in the list by its size, and use its number in place of `<n>`:

   ```text
   select disk <n>
   list partition
   ```

   Check the size twice: selecting the wrong disk gives the letter to a partition of your PC's own drive.

3. **Give the boot partition a letter.** It is the small partition of a few hundred MB, often listed as **System**. Use its number in place of `<n>`:

   ```text
   select partition <n>
   assign letter=P
   exit
   ```

4. **Edit cmdline.txt.** In the same administrator Command Prompt, run `notepad P:\cmdline.txt`. Notepad started from there runs as administrator and can save the file. Keep the file on **one single line**, add or remove the option, and save. To browse the partition instead, [Explorer++](https://explorerplusplus.com/) started with **Run as administrator** opens `P:\`.

5. **Remove the letter again** before you unplug the drive. In an administrator Command Prompt:

   ```text
   diskpart
   select volume P
   remove letter=P
   exit
   ```

#### With WSL

Attach the drive to WSL, then edit the file from Linux.

```powershell
# In PowerShell as administrator: find the drive number
Get-CimInstance -Query "SELECT * from Win32_DiskDrive"

# Attach partition 1 of that drive to WSL
wsl --mount \\.\PHYSICALDRIVE1 --partition 1 --type vfat
```

```bash
# Then, inside WSL
ls /mnt/wsl/PHYSICALDRIVE1p1/
nano /mnt/wsl/PHYSICALDRIVE1p1/cmdline.txt
```

## What the default line holds {#the-default-line}

The exact line is on the page for your image ([PS5 Bazzite Deck](/post-install/bazzite-boot-options#the-default-line), [other images](/post-install/other-boot-options#the-default-line)). What its common parts mean:

- `root=LABEL=…`: the partition Linux starts from; an [M.2 install](/installation/m2-install) changes it.
- `console=ttyTitania0`: the console's serial port, under Sony's name for it. Only matters when you debug over a serial cable.
- `mitigations=off`: the CPU vulnerability mitigations are off for speed. `mitigations=auto` turns them back on.
- `idle=halt`: try removing it if you notice micro-stuttering, see [GPU](/troubleshooting/gpu#performance-tips).

## Options {#options}

**Kernel:** *all* = every current kernel · *Deck* = PS5 Bazzite Deck · *upstream* = upstream `main` and its packages, and rmuxnet's kernel · *rmuxnet's* = rmuxnet's kernel only. Which kernel you run is on [Kernel setup](/post-install/kernel#what-is-where).

| Area | Parameter | What it does | Kernel | Details |
| --- | --- | --- | --- | --- |
| Display and HDMI | `amdgpu.force_1080p=1` | Only allows 1080p60: a safe mode to get a picture back. Remove it afterwards | all | [Display recovery](/troubleshooting/display#display-recovery) |
| Display and HDMI | `video=HDMI-A-1:3840x2160@60` | Forces a 4K mode | all | [HDMI](/troubleshooting/display#4k-display-black-screen-after-login) |
| Display and HDMI | `drm.edid_firmware=…` | Loads a custom EDID file | all | [Custom EDID](/troubleshooting/display#custom-edid-injection) |
| Display and HDMI | `hdmi.frl_4k120=0` | Never offers 4K at 120 Hz (upstream: turns native FRL off altogether) | all | [HDMI](/troubleshooting/display) |
| Display and HDMI | `ps5_cec.one_touch_play=0` | Doesn't turn the TV on and switch it to the console at boot. The TV's own CEC settings do the same | all | [HDMI](/troubleshooting/display) |
| Display and HDMI | `usbc_dp.enable=1` | DisplayPort output on the front USB-C port (USB-C displays, PS VR2). Not with the boot drive in that port | all | [HDMI](/troubleshooting/display) |
| Display and HDMI | `usbc_dp.extra_device=<VID:PID,...>` | From v3.5.18: up to 5 more USB-C displays or adapters for `usbc_dp.enable=1`, by their USB vendor and product ID in hex; a range is `VID:PIDMIN-PIDMAX`. It replaces the default list: VIA, Realtek, Cypress, TI and ITE | Deck | [HDMI](/troubleshooting/display) |
| Display and HDMI | `hdmi.vrr_after_link=1` | Up to v3.5.25, FLAVA3: at 4K120, VRR is switched on once the HDMI link is up. On by default from v3.5.19; in v3.5.18 add it if VRR at 4K120 does not come on or goes wrong when a game with its own profile starts ([#147](https://github.com/VivaLaVent/ps5-bazzite-deck/issues/147)). `0` goes back to the shorter wait. From v3.6 always on | Deck | [VRR](/troubleshooting/display#vrr-on-flava3) |
| Display and HDMI | `hdmi.frl_yuv420=1` | From v3.5.19 (in v3.5.18 it had no effect on the M28U), FLAVA3: tries 4K120 as YCbCr 4:2:0, 8-bit and without HDR, on displays with HDMI 2.1 at 24 Gbit/s (FRL rate 3), such as the Gigabyte M28U. Off by default: on the M28U the screen stays black for about 7 seconds and goes back to 60 Hz. If you try it, post `sudo dmesg \| grep 4K120` in [#238](https://github.com/VivaLaVent/ps5-bazzite-deck/issues/238) | Deck | [HDMI](/troubleshooting/display) |
| Display and HDMI | `hdmi.vrr=<-1,0,1>` | 0 never offers VRR; Steam's **Settings → Display** also turns it off. From v3.5.25 also for VERDE, with -1 as the default: on with FLAVA3, off with VERDE, where it gives no signal. 1 switches it on there for tests | Deck | [VRR](/troubleshooting/display#vrr-on-flava3) |
| Display and HDMI | `hdmi.rgb_range=<0,1,2>` | RGB range flag sent to the TV: 1 full (default), 2 limited, 0 none | Deck | [RGB range](/troubleshooting/display#rgb-range) |
| Display and HDMI | `hdmi.tmds_khz=600000` | Uses this top HDMI clock in kHz (25000 to 600000) instead of the one the display's EDID reports. For TVs that offer 4K60 only as 4:2:0. From v3.4.6 | Deck | [4K60 only as 4:2:0](/troubleshooting/display#4k60-only-420) |
| Display and HDMI | `hdmi.verde_vrr=0` | VERDE, up to v3.5.20: no VRR, so Steam's VRR switch can't take the picture away (switching it on gives no signal on VERDE). From v3.5.21 that is the default, and `1` switches it on for tests. From v3.5.25 it is called `hdmi.vrr`; this name still works | Deck | [Display](/troubleshooting/display#vrr-on-flava3) |
| Display and HDMI | `hdmi.verde_freesync=1` | v3.5.20 to v3.5.25 only, VERDE: a test of VRR on monitors that only know AMD's FreeSync. Gave a black screen on the first one (LG HDR 4K). From v3.5.21 it needs `hdmi.verde_vrr=1` too, from v3.5.25 `hdmi.vrr=1` | Deck | [Display](/troubleshooting/display#vrr-on-flava3) |
| Display and HDMI | `hdmi.vrr_ps5=<-1,0,1>` | FLAVA3: also sends the VRR signal of the HDMI standard. From v3.5.23 the default is -1: for displays that have VRR but no FreeSync, such as many AV receivers and Sony TVs ([#278](https://github.com/VivaLaVent/ps5-bazzite-deck/issues/278)). 0 never, 1 always. In v3.5.22 it was off unless you set 1 | Deck | [VRR](/troubleshooting/display#vrr-on-flava3) |
| Display and HDMI | `hdmi.it_content=0` | From v3.5.23: no longer tells the TV that the picture comes from a computer and is a game. A test for old TVs that show everything blocky | Deck | [Display](/troubleshooting/display) |
| Display and HDMI | `hdmi.lifecycle=0` | From v3.5.23: leaves the HDMI chip running at power-off and sleep, as before. Only if the picture does not come back after one of them | Deck | [Display](/troubleshooting/display) |
| Display and HDMI | `hdmi.state_machine=0` | From v3.5.24: brings back the old way of setting the display up again after replugging, sleep and a change of VRR. Only if the picture stays away | Deck | [Display](/troubleshooting/display) |
| Display and HDMI | `hdmi.one_setup=0` | From v3.5.24, FLAVA3: a TV that is switched on after the console is set up twice, as before. Only if it has no sound then. Also while Linux runs: `echo 0 \| sudo tee /sys/module/hdmi/parameters/one_setup` | Deck | [Display](/troubleshooting/display) |
| Display and HDMI | `hdmi.audio_channels=<-1,0,2-8>` | How many sound channels the HDMI chip is set up for. From v3.6 the default, -1, follows what is playing: channels, sample rate and format. From v3.5.20 it did so on FLAVA3, for the channels only. Before that it was 2. 0 is the most the display lists; 0 and 2 to 8 are always 48 kHz | Deck | [Audio](/troubleshooting/audio) |
| Display and HDMI | `hdmi.short_setup=<0,1,2>` | From v3.5.25, FLAVA3: how long a change of resolution waits for the display. 2 until it reports the new signal (default), 1 as the PS5's system, 0 the longer fixed waits of v3.5.24. Try 1 or 0 if the picture stays away after a change. Also while Linux runs: `echo 0 \| sudo tee /sys/module/hdmi/parameters/short_setup` | Deck | [Display](/troubleshooting/display) |
| Display and HDMI | `hdmi.vrr_live=0` | v3.5.25 and v3.6, FLAVA3: sets the display up again when VRR is switched on, for displays that show no FreeSync or a smeared picture. From v3.6.1 that is the default, and `hdmi.vrr_live=1` brings the quicker switch back | Deck | [VRR](/troubleshooting/display#vrr-on-flava3) |
| Display and HDMI | `amdgpu.ps5_live_hdr=0` | From v3.5.25, FLAVA3: sets the display up again when HDR is switched on or off, as before. Only if the picture stays away then | Deck | [HDR](/troubleshooting/display#hdr) |
| Display and HDMI | `hdmi.frl_yuv422=0` | From v3.5.25, FLAVA3: sends 4K at 100 and 120 Hz as RGB with 6 bits per colour again, instead of YCbCr 4:2:2 with 10. Sharper coloured text on the desktop, rougher gradients | Deck | [4K at 120 Hz](/troubleshooting/display#4k120-over-hdmi-21-frl) |
| Display and HDMI | `hdmi.hdcp=<-2,-1,0,1,2,3>` | From v3.5.25, the new name of `hdmi.flava3_hdcp`, for both HDMI chips and with the same values. The default is -2 | Deck | [HDMI](/troubleshooting/display#display-settings) |
| Display and HDMI | `hdmi.flava3_hdcp=<-2,-1,0,1,2,3>` | The old name of `hdmi.hdcp`, still works. FLAVA3: the HDCP mode sent before each mode change, as upstream's `hdmi.hdcp_mode`: 0 on, 1 off, 2 on with HDCP 2.2, 3 off with the HDCP 2.2 bit; -1 sends none, as before v3.4.3. From v3.5.18 the default is -2: 2 on original PS5s with the power controller firmware of system software 4.50 or older (they stay black after the logo with 3), 3 on the others. v3.5.18 picks it too late: set 2 yourself on 4.03 and 4.50. Up to v3.5.17 the default is 3 | Deck | [HDMI](/troubleshooting/display#display-settings) |
| Display and HDMI | `amdgpu.ps5_dentist_kick=0`, `amdgpu.ps5_underflow_recovery=0` | Up to v3.5.25: switch off one part of the fix for a black screen at the start (v3.4.3, by Delta). From v3.6 it is always on | Deck | [HDMI](/troubleshooting/display#display-settings) |
| Display and HDMI | `hdmi.modes_100hz=1` | v2.6.1 to v2.6.3 only: offers 1080p, 1440p and 4K at 100 Hz on FLAVA3. From v2.7 these modes are always offered | Deck | [HDMI](/troubleshooting/display) |
| Display and HDMI | `hdmi.frl_yuv420=<0,1,2>` | 4:2:0 over native FRL: 0 off, 1 as a fallback (default), 2 preferred | upstream |  |
| Display and HDMI | `hdmi.frl_recovery=0` | Turns off the retries after a failed FRL link | upstream |  |
| Display and HDMI | `hdmi.allm=<0,1,2>` | Auto low latency mode: 0 off, 1 while the content type is Game (default), 2 always | upstream |  |
| Display and HDMI | `hdmi.hdcp_mode=<n>` | HDCP: 0 on, 1 off, 2 on with HDCP 2.2, 3 off with the HDCP 2.2 bit set (default), -1 keep | upstream |  |
| Display and HDMI | `hdmi.extended_modes=<0,1,2>` | Modes the chip can drive but the EDID doesn't list: 0 off, 1 offered (default), 2 preferred | upstream |  |
| GPU and memory | `amdgpu.ps5_cu_unlock=3` | Unlocks the disabled compute units (40 instead of 36). Original PS5 and Slim only; artefacts on some consoles | all | [40 CU unlock](/troubleshooting/gpu#40-cu-unlock) |
| GPU and memory | `amdgpu.ps5_gfx_clock_gating=0` | Switches off the power saving of the graphics chip when it has little to do (clock gating). It also runs on the Pro from v3.5.24. Only if the console hangs or flickers | Deck | [GPU](/troubleshooting/gpu) |
| GPU and memory | `ttm.pages_limit=…` | Raises how much system memory the GPU may borrow (GTT). Only for games that run out of GPU memory | all | [VRAM](/troubleshooting/gpu#vram) |
| GPU and memory | `tsc=nowatchdog` | High-resolution timers. In PS5 Bazzite Deck's default line from v3.4.3; don't add it on a kernel without that release's display fix, most starts then end in a black screen | Deck | [Performance tips](/troubleshooting/gpu#performance-tips) |
| GPU and memory | `ps5_gpufreq.temp_limit=<50-95>` | Thermal limit of the GPU clock governor, 85 °C by default | Deck, upstream | [GPU](/troubleshooting/gpu) |
| GPU and memory | `amdgpu.ps5_viola_fw=0` | PS5 Pro: use the base PS5's GPU firmware (36 CUs). For comparisons and troubleshooting | Deck, upstream | [PS5 Pro](/troubleshooting/ps5-pro#gpu-driver) |
| GPU and memory | `ps5_fan.curve=1` | v2.6.1 to v3.4.5 only: starts with the kernel fan curve instead of the console's firmware control. From v3.4.6, `pwm1_enable` 2 selects the curve | Deck | [Fan control](/troubleshooting/fan#idle) |
| GPU and memory | `ps5_fan.target=75` | SoC target of the console's firmware fan control, 40 °C up to Sony's 91 °C (default 80; `0` = Sony's; from v2.8.1) | Deck | [Fan control](/troubleshooting/fan) |
| Game Mode | `lsm=landlock,lockdown,yama,integrity,apparmor,bpf` | Turns on the BPF LSM that Game Mode needs, on a kernel built without `bpf` in `CONFIG_LSM`. PS5 Bazzite Deck has it built in | all | [Kernel setup](/post-install/kernel#build-a-kernel-for-bazzite-game-mode) |
| USB and storage | `usb-storage.quirks=xxxx:yyyy:u` | Turns off UAS for one USB drive (`xxxx:yyyy` from `lsusb`): for SSDs or enclosures that disconnect or freeze | all | [Storage and USB](/troubleshooting/storage) |
| USB and storage | `rootwait rootdelay=60` | Waits up to 60 seconds for a slow USB drive | all | [Storage and USB](/troubleshooting/storage) |
| USB and storage | `usbcore.autosuspend=-1` | Stops USB devices from sleeping; already the kernel's default on PS5 Bazzite Deck. From v3.5.11, devices on the APU's USB controllers sleep after 2 seconds anyway ([#200](https://github.com/VivaLaVent/ps5-bazzite-deck/pull/200)) | all | [Storage and USB](/troubleshooting/storage) |
| USB and storage | `xhci_pci.ps5_ariel_lpm=0` | From v3.5.11: turns off the USB 3 link power states on the APU's USB controllers. Try it when a USB device lags, drops out or doesn't come back | Deck | [Storage and USB](/troubleshooting/storage) |
| CPU and power | `processor.ps5_c2=0` | Idle CPU cores no longer switch off (C2). Try it when the console hangs, stutters or loses sound or Wi-Fi. C2 is on from v3.5.15 on the original PS5 and the Slim, from v3.5.17 on the Pro | Deck |  |
| CPU and power | `ps5_cpufreq.core_rank=0` | From v3.5.12: busy programs no longer go to cores 1 to 7 first. The console runs core 0 slower than the others | Deck |  |
| CPU and power | `ps5.pcie_policy=0` | From v3.5.16: Linux's own PCIe settings for the devices behind the southbridge (Ethernet, disc drive, USB, Wi-Fi, M.2) instead of the PS5 system's | Deck |  |
| CPU and power | `ps5.s2idle_tsc=0` | From v3.6 the time asleep is measured by the CPU's own counter, so the clock is right after sleep. `0` takes it from the console's clock chip again, which counts whole seconds | Deck |  |
| Network | `mts.recovery=0` | From v3.5.17: a failed Ethernet chip is no longer reset and started again | Deck | [Ethernet](/troubleshooting/ethernet) |
| Network | `moal.ps5_hang_recover=0` | From v3.6 the driver restarts the original PS5's NXP Wi-Fi chip when it stops answering, at most three times in ten minutes. `0` leaves Wi-Fi off then, as before | Deck |  |
| Bluetooth | `btusb.ps5_tx_ep=<n>` | Bluetooth send endpoint on the Slim's MediaTek chip. Gone from PS5 Bazzite Deck in v3.6 | Deck, rmuxnet's | [Bluetooth](/troubleshooting/bluetooth#mediatek-on-the-slim) |
| Bluetooth | `btusb.ps5_page_scan=0` | From v3.5.17: Linux listens for a paired controller all the time, so it connects on the first press of PS. `0` goes back to listening now and then: use it on a Slim with v3.5.17 to v3.5.19, where a connected controller stops reacting. From v3.5.20 only the Marvell chip listens all the time | Deck | [Bluetooth](/troubleshooting/bluetooth) |
| Bluetooth | `xhci_hcd.salina_poll=<0,1>` | From v3.5.17: `1` also checks the internal Bluetooth controller's USB host every millisecond, as up to v3.5.16. From v3.5.19 that is the default on the Pro, and `0` everywhere else | Deck | [Bluetooth](/troubleshooting/bluetooth#mediatek-on-the-pro) |
| Bluetooth | `btusb.ps5_ep_resync=1` | PS5 Pro: resyncs the Bluetooth endpoints after the firmware setup | rmuxnet's | [Bluetooth](/troubleshooting/bluetooth#mediatek-on-the-pro) |

On upstream kernels, `/sys/module/hdmi/parameters/` also shows read-only state: `frl_rate`, `frl_rate_max`, `frl_failed` (write `N` to try FRL again), `allm_sink`, `allm_active` and `recovery_status`.

## vram.txt {#vram}

`vram.txt` sets the GPU's dedicated memory as a **hexadecimal byte count**, not megabytes. The sizes, and which to choose, are on [VRAM](/troubleshooting/gpu#vram).

### Edit vram.txt {#edit-vramtxt}

`vram.txt` sits next to `cmdline.txt` on the boot partition and holds one hexadecimal value. On the PS5, in a terminal (on PS5 Bazzite Deck: Desktop Mode → **Konsole**):

```bash
E=$(for d in /efi /boot/efi; do sudo test -f $d/cmdline.txt && echo $d && break; done)
sudo cat $E/vram.txt                         # show
echo 180000000 | sudo tee $E/vram.txt        # 6 GB
```

The new value is used from the next start with the loader: power off, then start Linux with the loader as usual. From a PC, edit it like `cmdline.txt`, see [From a PC](#edit-from-a-pc).
