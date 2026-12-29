---
title: "Updating: bootc"
sidebar_label: bootc
sidebar_position: 1
description: "Update a bootc PS5 Bazzite Deck install: the one-time fix for v2.6.2 or older, Stable or Beta, a specific release, checking the version and rolling back."
hardware: [original, slim, pro]
applies_to: bazzite-deck
---

# Updating: bootc

Every command runs on the PS5, in a terminal (Desktop Mode → **Konsole**) or over SSH (password `ps5`).

## On v2.6.2 or older: once, first {#before-updating}

On v2.6.2 or older, or on an install from one of their disk images, run this once. It prints `ready to update`; without it every update and switch fails with `Failed to start ostree-finalize-staged.service`. On newer installs it does no harm.

```bash
sudo rm -f /etc/systemd/system/greenboot-set-rollback-trigger.service
printf '[Unit]\nDescription=No greenboot rollbacks on the PS5\n\n[Service]\nType=oneshot\nExecStart=/usr/bin/true\nRemainAfterExit=yes\n' | sudo tee /etc/systemd/system/greenboot-set-rollback-trigger.service >/dev/null
sudo systemctl daemon-reload && sudo systemctl start ostree-finalize-staged.service && echo "ready to update"
```

## Stable or Beta {#update-channels}

| Channel | Follows |
| --- | --- |
| **Stable** | The release marked **Latest**, plus Bazzite's updates a week after Beta |
| **Beta** | The newest pre-release, plus Bazzite's weekly updates |

To change channel, switch. The switch downloads the channel's newest build, which takes over at the next start with the loader; no update is needed afterwards.

```bash
sudo bootc switch ghcr.io/vivalavent/ps5-bazzite-bootc:beta
```

```bash
sudo bootc switch ghcr.io/vivalavent/ps5-bazzite-bootc:stable
```

Steam's **Settings → System → OS Update Channel** does the same switch. Between releases, both channels are rebuilt on Mondays with Bazzite's updates: an update then installs the same release with a newer build number. Stable gets what Beta has had for a week, so a mistake in Bazzite is noticed on Beta first. Stable is built from the release marked **Latest** itself, so a change reaches it only with the next stable release.

**A specific release:** switch to its version tag, for example `:v2.7.3` instead of `:beta`. The console then stays on that release, without weekly updates, until you switch to `:stable` or `:beta` again.

## Update {#updating}

Already on the channel you want: from v3.6, **Settings → System** in Steam looks for an update, installs it and asks you to restart. Or in a terminal, on any version:

```bash
sudo bootc upgrade
```

The update takes over at the next start with the loader. Use the loader from the same release: from v2.13 it brings a PS5 Pro's GPU firmware on that first start (up to v2.12.1, a Pro needs one start more).

- **`No update available`** means your channel has nothing newer, not that something is broken. On **Stable** that is the release marked **Latest**; pre-releases are only on **Beta**.
- **Steam finds no update on v3.5.25 or older**, whatever is available: use `sudo bootc upgrade` once to get to v3.6. From v3.6 it also finds nothing while the boot USB drive of an M.2 install isn't plugged in, because the update couldn't be started then. The patch notes Steam shows are Valve's for SteamOS, not this image's.
- **After the restart the PS5's own system starts once**, also with [warm reboots](/post-install/warm-reboot-bazzite-deck) on. Start with the loader as usual.
- **Your channel decides the kernel:** Stable gets the kernel of the release marked **Latest**, Beta the newest pre-release's. `uname -r` shows the same kernel across several releases (`7.3.1-viva` up to v2.7.3, `7.3.3-viva` from v2.8, `7.3.5-viva` from v3.0, `7.3.6-viva` from v3.2.1, `7.3.7-viva` from v3.4.3, `7.3.8-viva` from v3.4.6, `7.3.9-viva` from v3.5.5, `7.3.11-viva` from v3.6); the release itself is on the `deck=` line, see [Which version runs](#which-version-runs).
- **The loader isn't part of the update.** The `.elf` on your USB stick or in your payload manager stays as it is; replace it only when the release notes say so.
- **`mount: (hint) your fstab has been modified`** before the update starts is harmless.
- **The first start after an update** can still use the old VRAM size; power off and start with the loader once more, see [VRAM](/troubleshooting/gpu#vram).

### Packages you installed yourself {#layered-packages}

On bootc, `dnf install` changes don't survive an update. Prefer Flatpak (Bazaar), Homebrew or Distrobox, as on any Bazzite. A system package layered with `sudo rpm-ostree install <package>` stays through updates, but `bootc upgrade` and `bootc switch` refuse a system with layered packages. Update with `sudo rpm-ostree upgrade` instead, and change channel with `rpm-ostree rebase`, which keeps them:

```bash
sudo rpm-ostree rebase ostree-image-signed:docker://ghcr.io/vivalavent/ps5-bazzite-bootc:beta
```

`rpm-ostree status` lists the layered packages.

`rpm-ostree upgrade` doesn't apply the kernel options a new version adds. From v3.4.6 the system adds them by itself at the next start, and they take effect from the start after it; an option you removed stays removed. On v3.4.5, `ps5-report` lists the missing ones with the command that adds them.

## Which version runs {#which-version-runs}

```bash
grep -E '^(deck|version)=' /usr/share/ps5-bazzite-bootc/VERSION
```

`deck=` is the release (for example `v2.6.3`), `version=` the image build (`20261106.25`: the build date and a number). `ps5-report`'s **Install** line shows the channel and the build, `fastfetch` the release. `uname -r` shows only the kernel (`7.3.5-viva`), which is the same in several releases.

## Rolling back {#rolling-back}

The previous version stays on the drive after every update. To go back to it:

1. Run `sudo bootc rollback`.
2. **Power off** (not restart), then start with the loader as usual. With [warm reboots](/post-install/warm-reboot-bazzite-deck) on, a restart would skip the loader. Any loader starts the version you rolled back to, because it is already in place on the boot partition; use bazzite-bootc-loader from your release anyway, so the manual rollback below works with the same loader.
3. Check which version runs, see [Which version runs](#which-version-runs).

Running `sudo bootc rollback` again, then powering off, takes you forward to the newer version.

The loader doesn't need to know about rollbacks: at every shutdown, `ps5-bootc-sync` puts the version that starts next on the boot partition as `bzImage`, `initrd.img` and `cmdline.txt`, and keeps the previous version's kernel under `ostree/<id>/`. `ROLLBACK.txt` on the boot partition names both, and describes how to start the previous version from a PC if a new version doesn't start at all. That manual rollback **needs bazzite-bootc-loader**: it uses `path-override.txt`, and only this loader applies it to `cmdline.txt` and `vram.txt` as well as to the kernel and initrd. Another loader would start the previous kernel with the new version's `cmdline.txt`.

### Automatic rollback {#automatic-rollback}

From v3.4.10. `bootc` isn't available in the emergency shell, so when a start ends there the console goes back by itself:

1. The first such start only notes it: a `ps5-rollback:` line says that the next failed start goes back. Power off and start with the loader again.
2. The second in a row starts the previous version instead, straight away or after a restart to the PS5 (run the loader once more).
3. Once that version is running it becomes the default, as after `sudo bootc rollback`, and updates arrive as usual. `sudo bootc upgrade` fetches the newer version again when you want to retry it.

A previous version older than v3.4.10 (v3.4.5, for instance) doesn't do step 3. The console keeps starting it, also after later updates, until you finish there as `ps5-auto-rollback.txt` on the boot partition says: `sudo bootc rollback`, delete `/boot/efi/path-override.txt`, copy `/boot/efi/cmdline.txt.bak` over `/boot/efi/cmdline.txt`, then `sudo ps5-bootc-sync`.

It needs the boot USB drive plugged in and one previous version on it (`ls /boot/efi/ostree` shows one folder), and it leaves a rollback you set up by hand alone. If the previous version ends in the emergency shell too, the update isn't the cause: the rollback is undone, see [what the lines mean](/troubleshooting/error-messages#ps5-rollback).

:::note[Not tested]
The automatic rollback is new in v3.4.10 and hasn't been confirmed on a console yet.
:::
