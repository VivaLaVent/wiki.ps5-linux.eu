---
title: Booting Linux
sidebar_position: 2
description: Plug in the USB drive, set two PS5 settings, send the Linux loader and read what the PS5's LED tells you.
hardware: [original, slim, pro]
applies_to: all
---

# Booting Linux

With the image on the drive, booting is four things: the drive in the right port, a jailbreak, two PS5 settings, and the Linux loader sent to the console. The LED tells you what the console is doing.

## Plug the USB drive into the PS5

Use a fast port, see [USB ports](/getting-started/drives#usb-ports), and keep hubs, keyboards and mice off the fast ports until Linux is running.

## Jailbreak the PS5

Jailbreak your PS5 with the exploit for your firmware (see [Supported firmware](/getting-started/prerequisites#firmware)). Jailbreaking itself is not covered by this wiki.

:::danger[Send the Linux loader as the only payload]
etaHEN, kstuff and other payloads change the console in ways the Linux loader can't undo, so Linux doesn't boot after them. If one has already run, **restart the PS5**, jailbreak again and send only the Linux loader.

With an autoloader, put only the Linux loader `.elf` in `autoload.txt`. PS5 Bazzite Deck can keep that up to date for you: create the folder once with `sudo mkdir /boot/efi/ps5_autoloader` and restart, and every update puts its own loader and `autoload.txt` there (from v3.4.1). Delete the folder to stop. Some setups are more reliable with an older autoloader version than with the newest.
:::

There is no permanent jailbreak: the console starts clean every time, so every Linux session begins with the exploit. Once the exploit has run, the PS5 listens on port `9021` for the Linux loader.

## Required PS5 settings

Check these in the PS5 OS before you send the Linux loader. A settings reset or a firmware reinstall clears them, so check them again after either. A missing setting here is behind most "Linux won't boot" reports.

1. **Supply power to USB in rest mode** (required to boot):
   **Settings → System → Power Saving → Features Available in Rest Mode → Supply Power to USB Ports → Always**
2. **Disable HDMI Device Link** (required):
   **Settings → HDMI → Enable HDMI Device Link → Off**

**Recommended:**

- Disable automatic updates: **Settings → System → System Software → System Software Update and Settings**
- Disable automatic error reporting: **Settings → System → System Software → Report System Software Errors Automatically**

## Send the Linux loader

Send the loader you downloaded in [Get a PS5 Linux loader](/getting-started/loader) to the PS5; it comes from the same release as the image you picked in [Choose your image](/getting-started/which-image). Replace `$PS5IP` with the IP address shown on the PS5's screen:

```bash
socat -t 99999999 - TCP:$PS5IP:9021 < bazzite-bootc-loader-vX.Y.elf
```

With a payload manager in your jailbreak, you can also copy the `.elf` to the root of a USB stick, import it in the payload manager (for example **Scan USB payloads**, then **Get payloads**) and start it from its list. Stop any payloads it would load automatically first, so the loader is the only one.

The PS5 then goes into rest mode. Wait for the LED to turn **solid orange**, then press the power button.

:::tip[Waking the PS5 without pressing the button]
If you are testing repeatedly, you can wake the PS5 from rest mode with a DualSense or over HDMI-CEC instead of walking over to it. The [DualSense Bluetooth wake spoofer](https://github.com/deftdawg/pywakepsXonbt) lets another machine send the wake message over Bluetooth, without the real controller being in range.
:::

## Reading the LED

| LED | Meaning |
| --- | --- |
| Orange, blinking | Going into rest mode, wait |
| Orange, solid | Ready: press the power button now |
| White | Linux has booted |
| Blue, blinking slowly and never white | Linux didn't start, see [below](#blue-light) |
| White straight to solid orange, no blinking | Rest mode was refused; the power button starts the PS5 OS, see [Error messages](/troubleshooting/error-messages#rest-mode-error-back-to-the-ps5-login-screen) |
| Back to the PS5 OS | You pressed the power button too early, or USB power in rest mode is not enabled |

A white LED with no picture usually means Linux is running and only the display is stuck, see [Black screen](/troubleshooting/display#black-screen).

### Blue light keeps blinking {#blue-light}

The console woke up, but Linux never started. Hold the power button until the PS5 is off and try again. These helped others, easiest first:

1. Press the power button as soon as the orange light stops blinking, not minutes later.
2. Send only the Linux loader, after a fresh jailbreak: no etaHEN, kstuff or other payload before it.
3. Use the loader that belongs to your Linux version. For PS5 Bazzite Deck that is the `.elf` file from the same release.
4. Unplug the HDMI cable and plug it back in.
5. If it started after you updated the kernel yourself: put the previous kernel back on the boot partition (`bzImage.old`, renamed to `bzImage`). On PS5 Bazzite Deck, follow `ROLLBACK.txt` there instead.
6. Use an SSD instead of a USB stick, or flash the drive again.

Still blue? Post your model, system software, Linux version and loader in #support.

## Next steps

**[First boot](/installation/first-boot)**.
