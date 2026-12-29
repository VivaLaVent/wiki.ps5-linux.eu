---
title: Display and HDMI
sidebar_position: 2
description: Output modes, 4K at 120 Hz, VRR, HDR, black screens and display recovery on the PS5 HDMI chip.
hardware: [original, slim, pro]
applies_to: all
---

# Display and HDMI

Modes, black screens, 4K120, VRR and HDR. Performance once there is a picture is on [GPU](/troubleshooting/gpu).

## Quick answers {#display-settings}

| Problem | Do this |
| --- | --- |
| Black screen, console is running | [Get the picture back](#display-recovery), then [Black screen](#black-screen) |
| Stuck at 1080p | Choose the mode yourself: desktop display settings, or Steam's in Game Mode. 1080p60 is only the safe first mode |
| No 120 Hz, 4K120 or VRR | Needs a display that supports it; what each HDMI chip can do is under [Which modes work](#supported-resolutions) |
| HDR washed out | VERDE: HDR needs PS5 Bazzite Deck v3.0 or newer. See [HDR](#hdr) |
| Colours too dark or washed out without HDR | [RGB range](#rgb-range) |
| No picture until the HDMI cable is replugged | Turn off the TV's HDMI Device Link/CEC and auto input switching; report it with `ps5-report` |
| Black after choosing a mode | Desktop: wait 15 seconds, the old mode returns. Game Mode keeps it: [change the mode](#change-the-mode-from-a-desktop) over SSH |
| Black after the logo since v3.4.3, console running (original PS5 on system software 4.03 or 4.50, FLAVA3) | Over SSH: `sudo rpm-ostree kargs --append=hdmi.flava3_hdcp=2`, then restart. It stays set across updates. Without SSH: on a PC, add ` hdmi.flava3_hdcp=2` to the end of the line in `cmdline.txt` on the drive's boot partition, start once, then run the command above. From v3.5.25 the option is called `hdmi.hdcp=2`. From v3.5.19 this is picked by itself and the option can go (`sudo rpm-ostree kargs --delete=hdmi.flava3_hdcp=2`): confirmed on 4.03 and 4.50 ([#189](https://github.com/VivaLaVent/ps5-bazzite-deck/issues/189)) |
| Black after every change of resolution or refresh rate, until a cold start (FLAVA3) | Not fixed yet ([#97](https://github.com/VivaLaVent/ps5-bazzite-deck/issues/97)). Start in the mode you want; report with `ps5-report` |
| Black at the start now and then, fine at the next start | Start again with the loader. PS5 Bazzite Deck v3.4.3 has a kernel fix for it (by Delta) |
| TV dark at every mode after trying 4K120 | Unplug the TV's power for a minute, then start the console |
| A square of coloured noise stays on the screen in Game Mode, after switching from the desktop | Update to v3.5.18 or newer: gone on two original PS5s. On older versions, restart into Game Mode instead of using **Return to Gaming Mode** ([#201](https://github.com/VivaLaVent/ps5-bazzite-deck/issues/201)) |
| 4K60 missing, or only as 4:2:0 | [4K60 only as 4:2:0](#4k60-only-420) |
| Black screen in a game on a PS5 Pro | [PS5 Pro](/troubleshooting/ps5-pro#other-problems-on-the-pro) |

## Which modes work {#supported-resolutions}

<a id="the-two-hdmi-chips"></a><a id="why-only-certain-modes-exist"></a>

The console has one of two HDMI chips. Check yours: `sudo dmesg | grep "HDMI IC Type"` (`ps5-report` shows it too).

| Mode | FLAVA3 | VERDE |
| --- | --- | --- |
| 1080p60, 1080p120, 1440p60, 4K60 | ✅ | ✅ |
| 1440p120 | ✅ | ⚠️ PS5 Bazzite Deck v2.7+, few reports |
| 4K120 | ✅ on TVs that take the link, see [4K120](#4k120-over-hdmi-21-frl) | ✅ PS5 Bazzite Deck v3.0+ |
| 1080p100, 1440p100, 4K100 | ⚠️ PS5 Bazzite Deck v2.7+ | ⚠️ not 4K100 |
| 144/165 Hz, ultrawide, other modes the display lists (up to 600 MHz) | ⚠️ PS5 Bazzite Deck v2.7+ | ⚠️ only 1440p144, PS5 Bazzite Deck v3.4.7+ |
| HDR | ✅ | ✅ PS5 Bazzite Deck v3.0+ |
| VRR | ✅ | ⚠️ PS5 Bazzite Deck v3.4+, few reports |

A mode is only offered if the display accepts it. Monitors are less predictable than TVs: the same model can work for one person and stay black for another (panel revision, firmware, cable).

`amdgpu.force_1080p=1` in `cmdline.txt` limits the output to 1080p60. Keep it only for a display that shows nothing without it.

## Black screen {#black-screen}

First update: current kernels fix the most common cause, a failed link to the HDMI chip (`Link Training Error, could not get CR` in `dmesg`). <a id="link-training-error-the-most-common-cause"></a>

Then work down this list and stop when you have a picture:

1. Remove `video=DP-1:1920x1080@60` from `cmdline.txt`.
2. Add `amdgpu.force_1080p=1` to `cmdline.txt`.
3. Toggle HDCP in the PS5 settings (off if it was on, on if it was off).
4. Another cable, HDMI input or display.
5. An HDMI-to-VGA adapter in between: it has worked on monitors that refuse the direct connection.
6. [Switch TTY](#tty-switch).
7. HDMI Device Link off in the PS5 settings, see [Required PS5 settings](/installation/booting#required-ps5-settings).
8. Ask on [Discord](https://discord.gg/ps5linux) with a [report](#reporting-a-display-problem).

Specific cases:

- **PS5 Bazzite Deck v3.5.3 to v3.5.20, black with a cursor instead of Game Mode** <a id="no-automatic-login"></a>: the automatic login can stop working for good on a console whose clock starts in the past. The last line before the black screen can be `Failed to start user@959.service - User Manager for UID 959`. `journalctl -b -u sddm | grep -c 'Session crashed'` counts up if this is it. Log in over [SSH](/post-install/ssh) or with <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>F3</kbd> and run the line below. Fixed in v3.5.21.

  ```bash
  sudo touch -d @1 /etc/sddm.conf; sudo systemctl restart sddm
  ```

- **4K display, black or blue after login** <a id="4k-display-black-screen-after-login"></a>: in the PS5 OS set **Settings → Screen and Video → Video Output** to **2160p**, not Automatic, with 120 Hz off; add `video=HDMI-A-1:3840x2160@60` to `cmdline.txt`.
- **Black when switching to Desktop Mode** <a id="switch-to-desktop"></a> (`DTM TA is not initialized` in `dmesg`): over SSH, `steamos-session-select plasma`. Update the image; on PS5 Bazzite Deck from v2.6.1, a start with the loader goes to Desktop Mode without a switch.
- **No signal on a Gamescope image, link training error repeating:** Gamescope doesn't probe the display again. Update the kernel, or use a desktop image.
- **Black, but SSH works** <a id="black-screen-but-ssh-works"></a>: check the GPU firmware with `dmesg | grep -iE 'psp|ucode|firmware'` and `ls /lib/firmware/amdgpu/`, then [collect logs](/troubleshooting/getting-help#collect-logs-for-a-bug-report).

## Get the picture back {#display-recovery}

The console runs but the TV shows nothing. Get in with a keyboard (<kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>F3</kbd> for a text login) or over [SSH](/post-install/ssh).

### 1. Switch TTY {#tty-switch}

<kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>F2</kbd>, wait 3 seconds, <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>F1</kbd>. Over SSH: `sudo chvt 2; sleep 3; sudo chvt 1`. A USB keyboard may need replugging afterwards.

### 2. Change the mode {#change-the-mode-from-a-desktop}

**Game Mode** keeps the mode you chose in `~/.config/gamescope/modes.cfg`. Over SSH, move it aside and restart the session:

```bash
mv ~/.config/gamescope/modes.cfg ~/.config/gamescope/modes.cfg.bak
sudo systemctl restart display-manager
```

It comes back at the display's preferred mode. To set a mode directly, write it in gamescope's format, display name from `modes.cfg.bak`, before restarting: `echo 'LG Electronics LG TV SSCR2:2560x1440@120 1' > ~/.config/gamescope/modes.cfg`. Steam's own render resolution is separate (Game Mode → Settings → Display): with **Automatically set resolution** on, Steam renders at 1080p and scales up.

**KDE**, over SSH:

```bash
export XDG_RUNTIME_DIR=/run/user/$(id -u) DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/$(id -u)/bus WAYLAND_DISPLAY=wayland-0 QT_QPA_PLATFORM=wayland
```

```bash
kscreen-doctor -o                                   # outputs and their modes (the HDMI output is DP-1)
kscreen-doctor output.DP-1.mode.3840x2160@60        # resolution@refresh rate
kscreen-doctor output.DP-1.hdr.disable              # HDR off (enable = on)
kscreen-doctor output.DP-1.vrrpolicy.never          # VRR off (automatic = only full-screen apps, always)
```

Game Mode, VRR off: `export XDG_RUNTIME_DIR=/run/user/$(id -u) GAMESCOPE_WAYLAND_DISPLAY=gamescope-0; gamescopectl adaptive_sync 0`. To the desktop: `steamos-session-select plasma`.

### 3. Safe mode for one start

1080p60 only, which every display accepts. Set the mode you want from the desktop, then remove it again:

```bash
E=$(for d in /boot/efi /efi; do sudo test -f $d/cmdline.txt && echo $d && break; done)
sudo sed -i 's/[[:space:]]*$/ amdgpu.force_1080p=1/' $E/cmdline.txt && sudo systemctl poweroff
```

```bash
E=$(for d in /boot/efi /efi; do sudo test -f $d/cmdline.txt && echo $d && break; done)
sudo sed -i 's/ *amdgpu\.force_1080p=1//' $E/cmdline.txt && sudo systemctl poweroff
```

After a failed 4K120 attempt, add ` hdmi.frl_4k120=0` instead: it only takes that mode away.

## 4K at 120 Hz {#4k120-over-hdmi-21-frl}

FLAVA3 only, over HDMI 2.1 (FRL). Offered when the display announces FRL at 4 lanes × 8 Gbps or more and YCbCr 4:2:2. If the link doesn't come up within 6.5 seconds, the console falls back to the same size at the highest rate still offered.

- Check: `sudo dmesg | grep -e 4K120 -e 'over FRL'` (`4K120 possible`, `3840x2160@120 over FRL`).
- TV dark at every mode after a failed attempt: unplug the TV's power for a minute.
- Colours: from v3.5.25 it goes out as YCbCr 4:2:2 with 10 bits per colour, before that as RGB with 6. Coloured text on the desktop is a little less sharp; `hdmi.frl_yuv422=0` brings RGB back.
- Never offer it: `hdmi.frl_4k120=0` in `cmdline.txt`.
- GPU fault when switching between Game Mode and the desktop at 4K120: keep the desktop at 4K60.

## VRR {#vrr-on-flava3}

PS5 Bazzite Deck only. On FLAVA3 it is confirmed at 4K60, 1080p120, 1440p60 and 1440p120, and at 4K120 from v3.5.17 (before that it came on after some starts only). At 4K120 with a VRR profile per game, the first start of that game can go wrong up to v3.5.18: use v3.5.19 or later, or add [`hdmi.vrr_after_link=1`](/post-install/boot-options) on v3.5.18. Steam's VRR setting switches it.

**On a Slim or Pro with the VERDE chip, leave VRR off.** Switching it on gives no signal every time on one Slim (TCL C61B), with the official driver too, and nobody has reported it working. If the picture is gone: `sudo rpm-ostree kargs --append=hdmi.verde_vrr=0` over SSH, then restart. From v3.5.21 it is off by default there.

- No "Enable VRR" option: a display without a VRR range, or VRR off for that input on the TV. Some HDMI 2.1 TVs only show it from v3.5.18 ([#226](https://github.com/VivaLaVent/ps5-bazzite-deck/issues/226)). `sudo dmesg | grep "PS5 VRR"` says which.
- The range never goes below 48 Hz (OLEDs flicker below it): under 48 fps, frames are doubled in 100 and 120 Hz modes, and 60 Hz modes stay at 60.
- FreeSync-only monitors: from v2.7.1 on FLAVA3. A Slim or Pro with the VERDE chip shows `no HDMI VRR in the EDID` and offers no VRR on them. The test option `hdmi.verde_freesync=1` of v3.5.20 to v3.5.25 gave a black screen on the first monitor that tried it, and is gone in v3.6.
- **Through an AV receiver, the picture blanks for seconds at low frame rates**: fixed in v3.5.23 on FLAVA3. Some receivers pass on HDMI's own VRR but not FreeSync, and Linux only sent FreeSync's signal. Confirmed with a Marantz SR6015 ([#278](https://github.com/VivaLaVent/ps5-bazzite-deck/issues/278)).

**The screen goes black when you take a screenshot on the desktop**, twice for about 4 seconds at 4K120: KDE switches VRR on and off for the screenshot tool. Fixed in v3.5.25. On older versions, or if you made window rules of your own: **System Settings → Window Management → Window Rules → Add New**, window class **Exact Match** `org.kde.spectacle`, add the property **Adaptive sync** and choose **Force** and **No**.

**Brightness that jumps when the mouse moves** comes from VRR on **Always**: the desktop drops to a low refresh rate while nothing moves, and many TVs are a little brighter or darker there. Use **Automatic**, which uses VRR only for full-screen apps and games.

## HDR {#hdr}

FLAVA3, and VERDE from PS5 Bazzite Deck v3.0. On VERDE, HDR goes out as 12-bit YCbCr 4:2:2, and 4K at 100/120 Hz over FRL as 10-bit with HDR. If a VERDE console shows wrong colours since v3.0, switch the new parts off, then start with the loader: `sudo rpm-ostree kargs --append=hdmi.verde_infoframes=0 --append=hdmi.verde_deep_colour=0 --append=hdmi.verde_frl=0`. If it doesn't start at all: on a PC, add ` hdmi.verde_infoframes=0 hdmi.verde_deep_colour=0 hdmi.verde_frl=0` to the end of the line in `cmdline.txt` on the drive's boot partition.

On FLAVA3, HDR goes out as 12-bit 4:2:2 only at **1080p60 or 4K60**. Washed out: check which the kernel used, with HDR on:

```bash
echo 'file drivers/ps5/hdmi* +p' | sudo tee /sys/kernel/debug/dynamic_debug/control
sudo dmesg | grep 'hdmi: setup:' | tail -3
```

`12 bpc YCbCr 4:2:2` is the HDR path. `8 bpc RGB` means another mode is set, or Game Mode didn't ask for BT.2020.

## RGB range {#rgb-range}

Dark or washed-out colours without HDR: set the TV's HDMI black level to match. PS5 Bazzite Deck sends full range by default.

`hdmi.rgb_range=` in `cmdline.txt`: `1` full (default), `2` limited, `0` lets the TV decide. Leave the desktop's own RGB range setting on Automatic.

## TVs that drop to HDMI 1.4 modes

4K60 RGB, 120 Hz and VRR disappear a few seconds after the start. PS5 Bazzite Deck writes the SCDC data such TVs expect; on other images, update the kernel.

## 4K60 only as 4:2:0 {#4k60-only-420}

**Check the TV's own setting first.** On Samsung TVs, switch on **Input Signal Plus** for the PS5's HDMI port (Settings > General or Connection > External Device Manager; called **HDMI UHD Color** up to 2018). While it is off, the port takes 4K60 only as 4:2:0. Other brands have a similar setting per port, often called enhanced or deep color. Restart Linux afterwards.

Some TVs report a lower top HDMI clock in their EDID than they take, and then list 4K60 only as 4:2:0, or not at all. From v3.4.6, PS5 Bazzite Deck can use another limit. On the PS5 in Linux:

```bash
sudo rpm-ostree kargs --append=hdmi.tmds_khz=600000
```

Then power off and start with the loader. `600000` is 600 MHz, the most the driver offers. If the picture stays black: on a PC, remove ` hdmi.tmds_khz=600000` from the line in `cmdline.txt` on the drive's boot partition, start with the loader, then run `sudo rpm-ostree kargs --delete=hdmi.tmds_khz=600000`.

:::note[Not tested on VERDE]
Tested by niko86c on a FLAVA3 console with a Samsung TV that reports 300 MHz.
:::

## Custom EDID {#custom-edid-injection}

For a display whose EDID isn't read correctly:

1. Dump the EDID on another PC (Linux: `cat /sys/class/drm/card*/edid` with the monitor connected).
2. Copy it to `/lib/firmware/edid/my_edid.bin` on the Linux partition.
3. Add `drm.edid_firmware=DP-1:edid/my_edid.bin` to `cmdline.txt`.

Capture cards are displays too, see [Capture cards](/troubleshooting/peripherals#capture-cards).

## Display link lock (older kernels) {#display-link-lock}

Only for a kernel without the link training fix: black after the start or after a mode change, with `Link Training Error` in `dmesg`. PS5 Bazzite Deck locks the link itself.

Without a restart:

```bash
echo "4 0x1e" | sudo tee /sys/kernel/debug/dri/0/DP-1/link_settings
echo 1 | sudo tee /sys/kernel/debug/dri/0/DP-1/trigger_hotplug
```

If it stays black, wait for `hdmi: got real edid` in `dmesg` and run the second line again. On KDE try the [TTY switch](#tty-switch) first: a hotplug can make KWin lose the screen.

At every start:

```bash title="/usr/local/bin/dp-link-lock"
#!/bin/sh
f=/sys/kernel/debug/dri/0/DP-1/link_settings
mountpoint -q /sys/kernel/debug || mount -t debugfs none /sys/kernel/debug
for i in $(seq 60); do [ -e "$f" ] && break; sleep 0.5; done
echo "4 0x1e" > "$f"
```

```ini title="/etc/systemd/system/dp-link-lock.service"
[Unit]
Description=Lock DP-1 link to 4x HBR3 (PS5 HDMI converter)
After=systemd-modules-load.service sys-kernel-debug.mount
Before=display-manager.service

[Service]
Type=oneshot
RemainAfterExit=yes
ExecStart=/usr/local/bin/dp-link-lock

[Install]
WantedBy=multi-user.target
```

```bash
sudo chmod +x /usr/local/bin/dp-link-lock && sudo systemctl enable dp-link-lock
```

After a restart, `cat /sys/kernel/debug/dri/0/DP-1/link_settings` shows `Preferred: 4 0x1e`.

## Report a display problem {#reporting-a-display-problem}

1. Make it happen: choose the mode or setting that fails, wait 15 seconds, then run this line. It only reads, and saves `display-log-<time>.txt` in your home folder and on the boot partition:

```bash
F=~/display-log-$(date +%H%M).txt; { echo "== version"; cat /usr/share/ps5-bazzite-bootc/VERSION 2>/dev/null; cat /etc/os-release | head -2; uname -v; cat /proc/cmdline; echo "== EDID (base64)"; sudo cat /sys/class/drm/card0-DP-1/edid | base64 -w0; echo; echo "== modes offered"; cat /sys/class/drm/card0-DP-1/modes | sort | uniq -c; echo "== current mode and VRR"; sudo grep -E "crtc\[|enable=|active=|mode:|vrr_enabled" /sys/kernel/debug/dri/0/state 2>/dev/null | head -20; echo "== HDMI chip"; sudo dmesg | grep -i -e "hdmi" -e "VRR" -e "FRL" -e "re-arm" | tail -60; echo "== compositor"; journalctl --user -b --no-pager -o cat 2>/dev/null | grep -i -e "drm:" -e "modeset" -e "vrr" -e "adaptive" -e "edid" | tail -40; } > $F 2>&1; E=$(for d in /boot/efi /efi; do sudo test -f $d/cmdline.txt && echo $d && break; done); sudo cp $F $E/ 2>/dev/null; echo "saved $F"
```

2. Post the file on [Discord](https://discord.gg/ps5linux) with: the TV or monitor model, HDMI port and cable; what you chose and what you saw; the display's VRR, enhanced-format and game-mode settings; and the last release it worked on.

Reading the driver's log yourself: `sudo dmesg | grep -i -e hdmi -e VRR -e FRL -e re-arm | tail -60`

| Line | Meaning |
| --- | --- |
| `HDMI IC Type` | FLAVA3 or VERDE |
| `hdmi: got real edid` | The display's EDID arrived; before it, the kernel only knows a fallback |
| `PS5 VRR: available …` / `not available (…)` | Why VRR is or isn't offered |
| `4K120` lines | Whether the display qualifies and whether the link came up |
| `Link Training Error, could not get CR` | The link to the HDMI chip failed, see [Black screen](#black-screen) |

The EDID, for a paste: `sudo cat /sys/class/drm/card0-DP-1/edid | base64 -w0; echo`. Decoded: `sudo edid-decode /sys/class/drm/card0-DP-1/edid`.

## Kernel parameters

All display parameters are on [Boot options](/post-install/boot-options#options). PS5 Bazzite Deck v2.10 to v3.4.5 had test switches for parts of the display driver (`hdmi.rearm`, `hdmi.edid_keep`, `hdmi.scdc_writes`, `hdmi.sleep_mute` and later `hdmi.bt2020_rgb` and four `hdmi.verde_` ones, all on by default). From v3.4.6 what they switched is always on, and setting them has no effect. From v3.6 the same goes for `hdmi.vrr_after_link`, `hdmi.vrr_step_ms`, `hdmi.verde_1440p_high`, `amdgpu.ps5_dentist_kick` and `amdgpu.ps5_underflow_recovery`, and `hdmi.verde_freesync` is gone. An option that no longer exists is taken out of `cmdline.txt` by itself.
