---
title: Known issues
sidebar_position: 1
description: What isn't solved yet in the current versions of PS5 Bazzite Deck, and what helps until it is.
hardware: [original, slim, pro]
applies_to: bazzite-deck
---

# Known issues

What isn't solved yet in PS5 Bazzite Deck v3.6 to v3.6.2, with what helps until it is. If yours isn't here, look it up under [Troubleshooting](/troubleshooting/getting-help) or report it with [`ps5-report`](/troubleshooting/getting-help#collect-logs-for-a-bug-report).

## Starting and updating

| Problem | What helps |
| --- | --- |
| The PS5's own system crashes while the loader starts Linux, about once in 100 starts | Start the console and the loader again. If it happens more often, report it with your model and system software |
| PS5 Pro on system software 12.20: a blinking blue light instead of Linux | The loader of v3.4.5, see [Blinking blue light on 12.20](/troubleshooting/ps5-pro#pro-1220) |
| PS5 Pro with 36 compute units instead of 60 | [GPU firmware](/troubleshooting/ps5-pro#gpu-firmware); if it stays at 36, the loader of [v3.5.8](https://github.com/VivaLaVent/ps5-bazzite-deck/releases/tag/v3.5.8) |
| System software 8.xx and 9.xx can't start Linux | The official loader doesn't support them, see [Prerequisites](/getting-started/prerequisites) |
| The partition table of the M.2 is gone (two consoles, after an update to v3.4.3) | Write it back from the saved copy, see [If the M.2 install is gone](/installation/m2-bazzite-deck#partition-table) |
| After an automatic rollback to v3.4.9 or older, the console stays on that version | The last step in `ps5-auto-rollback.txt`, see [Automatic rollback](/updating/bootc#automatic-rollback) |

## Picture and sound

`ps5-report` names your HDMI chip, FLAVA3 or VERDE, on its first lines.

| Problem | What helps |
| --- | --- |
| VERDE, v3.6 only: no sound after the start | v3.6.1. Until then, change the resolution once after each start, or `sudo rpm-ostree kargs --append=hdmi.audio_channels=2` and restart. Take the option out again after the update (`--delete`) |
| VERDE: VRR gives no signal | Leave it off, as it is by default |
| FLAVA3, v3.5.25 and v3.6: no FreeSync, or a picture that smears while nothing moves, once VRR is on ([#358](https://github.com/VivaLaVent/ps5-bazzite-deck/issues/358)) | v3.6.1. Until then, `sudo rpm-ostree kargs --append=hdmi.vrr_live=0` and restart. Take the option out again after the update (`--delete`) |
| VERDE: the display code that is new since v3.5.24 has run on three consoles, all with a picture (two Slims, an original at 4K120) | If the picture stays away on yours: `sudo rpm-ostree kargs --append=hdmi.state_machine=0` over SSH, then restart. Report it either way |
| VERDE: 5.1 or 7.1 comes out as stereo | v3.6.1 has a fix that isn't confirmed yet, without any option, see [Audio](/troubleshooting/audio) |
| No HDMI sound at 4K60 and 1440p120 on some displays | 1440p60 or 1080p120, see [#274](https://github.com/VivaLaVent/ps5-bazzite-deck/issues/274) |
| Black after a change of resolution on some original PS5s, until a cold start | Start in the mode you want and don't change it. Newer versions have a fix that fits, not confirmed yet |
| 4K120 isn't offered on a display with HDMI 2.1 at 24 Gbit/s, such as the Gigabyte M28U | From v3.6.2: `sudo rpm-ostree kargs --append=hdmi.frl_yuv420=1` and restart, with VRR off at first ([#238](https://github.com/VivaLaVent/ps5-bazzite-deck/issues/238)). On older versions 1440p at up to 144 Hz |
| 4K60 isn't offered, or only as 4:2:0 | [4K60 only as 4:2:0](/troubleshooting/display#4k60-only-420) |
| Switching between Game Mode and the desktop with HDR on shows several black screens, and can fail | Turn HDR off before you switch |

## Wi-Fi, games and accessories

| Problem | What helps |
| --- | --- |
| NXP Wi-Fi chip (original PS5, some Slims): your 5 GHz network isn't in the list | Disconnect from Wi-Fi, then open the list again |
| PS5 Pro: Wi-Fi stays connected without internet for two or three minutes (one console) | It comes back by itself. Run `ps5-report` at that moment and post it: the cause isn't known yet |
| A game drops Game Mode to the desktop as it starts, with `flip error: Cannot allocate memory` in the log | Update to v3.6, which reserves more room by itself. On an older version: `sudo rpm-ostree kargs --append=amdgpu.ps5_scanout_segment=320`, then restart |
| Very demanding games can stall, with `Couldn't update BO_VA` in the log (seen with Forza Horizon 6) | Reported on v3.4.4 and not confirmed as fixed: report it if it still happens |
| A MOZA R5 wheel base isn't found | Not solved yet, see [#334](https://github.com/VivaLaVent/ps5-bazzite-deck/issues/334) |
