---
title: Audio
sidebar_position: 10
description: HDMI audio status on PS5 Linux, and fixes for audio going to the controller, delay and periodic hiccups.
hardware: [original, slim, pro]
applies_to: all
---

# Audio

Sound goes out over HDMI with the picture.

## Quick answers

| Problem | Do this |
| --- | --- |
| Sound comes from the controller | A DualSense on a USB cable is also a sound card. Choose the HDMI output: GNOME **Settings → Sound → Output**, KDE **System Settings → Sound**, Game Mode **Settings → Audio → Output Device**. If it keeps switching back, connect the controller over Bluetooth |
| With 5.1 or 7.1, every channel comes out of all speakers of a soundbar on the TV's eARC | Switch **passthrough** off and on again in the TV's sound settings. Turning the TV and soundbar off and on didn't help (seen with a Hisense U7SG) |
| HDMI sound at 1440p60 or 1080p120, silence at 4K60 and 1440p120 | Seen on two consoles (TCL C845, JMGO projector), not solved yet: use 1440p60 or 1080p120 for now, and report your console and display in [#274](https://github.com/VivaLaVent/ps5-bazzite-deck/issues/274) |
| 5.1 or 7.1 only plays on the two front speakers (PS5 Bazzite Deck v3.5.20) | Choose the surround output first, then change the resolution once. Fixed in v3.5.21 |
| The HDMI output is listed but silent | Switching the sound server from PipeWire to PulseAudio has helped on some images |
| No HDMI sound at all on a monitor, fine on a TV | No fix yet: use a USB or Bluetooth audio device |
| Sound lags behind the picture | Update the kernel. If it remains, set the output to **Digital Surround 5.1 (HDMI)** instead of Digital Stereo |
| Only two channels with 5.1 or 7.1 on a console with the FLAVA3 chip (`ps5-report` names the chip) | PS5 Bazzite Deck v3.5.20 or later: choose the 7.1 or 5.1 output, the chip follows. Older versions, or if that doesn't work: `sudo rpm-ostree kargs --append=hdmi.audio_channels=8`, restart, and choose the output. With that option all eight channels worked on one original PS5 through an LG TV and soundbar, at 4K120 too, and stereo kept working with only the TV's own speakers ([#132](https://github.com/VivaLaVent/ps5-bazzite-deck/issues/132), fitamix) |
| Only two channels with 5.1 or 7.1 on a Slim or Pro with the VERDE chip | Update to v3.6: until then the chip was only ever started for two channels, also with `hdmi.audio_channels=8`. Remove that option and choose the 5.1 or 7.1 output. Not confirmed on a console yet: please report on [#132](https://github.com/VivaLaVent/ps5-bazzite-deck/issues/132) |
| 5.1 or 7.1 works at 4K60 and 1440p, but is stereo at 4K120 (FLAVA3) | Update to v3.5.18 or newer; on older versions, use 4K60 or 1440p120 for surround sound. Confirmed on an original PS5 with 5.1 |
| A dropout every 40 seconds through a DisplayPort-to-HDMI adapter | Update the kernel |
| Bluetooth headphones crackle or cut out | Linux picks LDAC when the headphones know it, and that needs the most of the radio. Desktop Mode: **System Settings → Sound**, choose the profile with **AAC** or **SBC** for the headphones. Put Wi-Fi on 5 GHz too |
| No sound from the controller's speaker or headphone jack | Only over USB, see [DualSense](/post-install/dualsense#controller-quirks) |
