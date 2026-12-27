---
title: "Install to the M.2: PS5 Bazzite Deck"
sidebar_label: PS5 Bazzite Deck
sidebar_position: 1
description: Move a running PS5 Bazzite Deck system to the PS5's M.2 SSD with ps5-m2-install, and back.
hardware: [original, slim, pro]
applies_to: bazzite-deck
---

# Install to the M.2: PS5 Bazzite Deck

PS5 Bazzite Deck moves the system you are running onto the M.2. Nothing is reinstalled: your games, settings and files come along, and the system starts exactly as you left it. The USB drive also keeps `/boot`, which holds the kernels of all installed versions.

First [install the drive and run `m2_init`](/installation/m2-install). Only `m2_init` from ps5-linux-tools: its `install.sh` adds a fan and CPU control beside PS5 Bazzite Deck's own. Then, on the PS5 in a terminal (password `ps5`):

1. **Move the system:**

   ```bash
   sudo ps5-m2-install
   ```

   It shows what it copies and asks you to type `yes`; everything on the M.2's Linux partition is erased. The copy takes 10 to 30 minutes and shows its progress. At the end it checks that `cmdline.txt` (and on bootc every boot entry) starts the M.2.

   On v3.4.7 to v3.5 the copy ends with `rsync error: some files/attrs were not transferred (code 23)` and the install stops there: SELinux doesn't let rsync take the label off a file. v2.5.1 and older say `command not found` or stop with `would change RO state`. In both cases run the current one straight from the repository instead:

   ```bash
   curl -fsSLo /tmp/ps5-m2-install https://raw.githubusercontent.com/VivaLaVent/ps5-bazzite-deck/main/tools/ps5-m2-install.sh && sudo bash /tmp/ps5-m2-install
   ```

   For `--back` later, run the same with `--back` at the end.

   Another image, such as CachyOS or Ubuntu, never has the command: follow [Other images](/installation/m2-other-images) there.

2. **Power off and start with the loader.** The system now starts from the M.2: `findmnt /` shows an `nvme` partition as its source. The first start can show a grey or black screen: power off once more and use the loader again.

To go back to the USB system: `sudo ps5-m2-install --back` (or the download line above with `--back`), then power off and start with the loader. The copy on the M.2 stays; running `sudo ps5-m2-install` again from the USB system replaces it.

**Updates work as before,** with `sudo bootc upgrade`. Keep the USB drive plugged in for them.

## Use a smaller USB drive {#small-usb}

With the system on the M.2, the USB drive only holds the boot files. They fit on a stick of 8 GB or more, which is too small to flash the image on. Copy the partitions instead, on a Linux PC or with a GParted live USB:

1. In GParted, give the new stick a new partition table of the type `gpt`. This erases the stick.
2. Copy and paste these partitions from your current boot drive: the 1 GB one (`/boot`), the FAT32 one named `boot`, and the 1 MB one if there is one. Leave out the big one.
3. Unplug the old drive, plug the stick into the PS5 and start with the loader. Never plug both in together: their partitions have the same IDs.

Keep the old drive until the stick has worked for a few starts and one update. Three people did this with v2.10 to v2.14; it hasn't been reported for a newer version yet.

## If the M.2 install is gone {#partition-table}

Two M.2 installs lost their partition table after an update to v3.4.3, and the cause is still unknown. Copy your files from an M.2 install somewhere safe before you update it.

From v3.4.6, PS5 Bazzite Deck saves a copy of the M.2's partition table at every start, on the USB drive's boot partition and in `/var/lib/ps5-m2` on the M.2. If the console no longer starts from the M.2 and the drive shows no partition, the table can be written back from that copy with the M.2 in a Linux PC: follow [M.2 recovery](https://github.com/VivaLaVent/ps5-bazzite-deck/blob/main/docs/m2-recovery.md). Nothing is written until you type `yes`. In a running USB system, `sudo ps5-m2-install --restore-steps` shows the same steps for your drive.

:::warning[Don't reinstall over it]
`ps5-m2-install` erases the M.2's Linux partition, files included, and `m2_init` writes a new partition table over what is left of the old one. Restore the table first, or ask for help on Discord.
:::

## Starting without the USB drive (experimental) {#usb-free}

With the system on the M.2, the loader can also take its files from the PS5's own storage, so no USB drive is needed for a normal start. It is still being tested: keep the USB drive, it is the way back in.

1. **Move `/boot` to the M.2 as well.** Started from the USB drive as usual:

   ```bash
   sudo ps5-m2-install --boot
   ```

   Power off and start with the loader, USB drive still plugged in. `findmnt -no SOURCE /boot` now shows an `nvme` partition. **Do not skip this step:** without it Linux starts and then stops in emergency mode, because `/boot` is still on the drive you unplugged.

2. **Copy the loader's files to the PS5's storage.** In the PS5 system, with an FTP payload: `bzImage`, `initrd.img`, `cmdline.txt` and `vram.txt` from the USB drive's `boot` partition go into `/data/PS5/Linux/`. A PC reads that partition directly.

3. **Start with `bazzite-bootc-loader` v2.13 or newer, without the USB drive.** Older loaders don't hand Linux the Wi-Fi firmware, Bluetooth pairings and PS5 Pro GPU firmware in this setup.

**Updating:** the files in `/data/PS5/Linux/` belong to the version you copied them from, so copy them again after every update and every `sudo bootc rollback`, before the next start. Both change the `ostree=` path in `cmdline.txt`; starting the old files then ends in an emergency shell.

- **With the USB drive:** start once with it plugged in, run `sudo bootc upgrade`, power off, and copy the four files again (step 2).
- **Without it:** after `sudo bootc rollback`, start at step 2; after an update, at step 1.

  1. Download the update and write it to `/boot` now instead of at power-off:

     ```bash
     sudo bootc upgrade
     sudo mount -o remount,rw /sysroot
     sudo mount -o remount,rw /boot
     sudo systemctl stop ostree-finalize-staged.service
     ```

  2. Put the new loader files in a folder and check them:

     ```bash
     mkdir -p ~/ps5-boot && sudo ps5-bootc-sync --esp ~/ps5-boot
     grep -o 'ostree=[^ ]*' ~/ps5-boot/cmdline.txt /proc/cmdline
     ```

     The two `ostree=` paths differ when the files are the new version's. If you added options to `cmdline.txt` yourself, add them to `~/ps5-boot/cmdline.txt` too.

  3. Copy `bzImage`, `initrd.img` and `cmdline.txt` from `~/ps5-boot` to a PC (scp, WinSCP or another SFTP client), power off with `sudo poweroff`, and put them into `/data/PS5/Linux/` with an FTP payload, replacing the old ones. `vram.txt` stays.
  4. Start with the loader as usual.

| Problem | Do this |
| --- | --- |
| Emergency mode, "the root account is locked" or a shell | Step 1 was skipped, or the files are from before an update. Plug the USB drive in and start with it: that always works. Then do step 1, or copy the files again |
| "Couldn't find specified OSTree root" | The files in `/data/PS5/Linux/` are older than the system. Start with the USB drive and copy them again |
| No Wi-Fi or no controller pairing without the USB drive | The loader is older than v2.13 |
