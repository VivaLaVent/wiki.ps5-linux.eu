---
title: "Boot options: PS5 Bazzite Deck"
sidebar_label: Boot options
sidebar_position: 2
description: PS5 Bazzite Deck's default cmdline.txt line, how to add kernel options the bootc way, and lowmem_reclaim.txt.
hardware: [original, slim, pro]
applies_to: bazzite-deck
---

# Boot options: PS5 Bazzite Deck

How `cmdline.txt` and `vram.txt` work, how to edit them from a PC, and every option are on [Boot options](/post-install/boot-options).

## The default line

The line is written from the system's own kernel arguments: `root=` names the partition by UUID, `ostree=` the version to start, and from v2.7.1 `firmware_class.path=/etc/firmware` lets the IW620 Wi-Fi driver find its firmware at its first load. From v3.4.3 it also holds `tsc=nowatchdog` (high-resolution timers) and `thp_anon=` and `thp_shmem=` (large memory pages in every size), all three by Delta.

## Add or remove an option {#edit}

`cmdline.txt` is written from the system's own kernel arguments at every start and shutdown. Add an option the bootc way, so it survives updates and rollbacks:

```bash
sudo rpm-ostree kargs --append=amdgpu.force_1080p=1      # add
sudo rpm-ostree kargs --delete=amdgpu.force_1080p=1      # remove
```

An option added to `cmdline.txt` from a PC, for example when the screen stays black, is kept too.

Changes take effect at the next start with the loader.

Every option, and which kernel has it, is on [Boot options](/post-install/boot-options#options).

## vram.txt

`vram.txt` isn't managed by the image: updates and rollbacks leave your value alone. [PS5 Hardware Control](/post-install/decky#ps5-hardware-control) and ps5-hwcon-gui change the same file from Game Mode or the desktop.

## lowmem_reclaim.txt (extra RAM on 13.60, experimental) {#lowmem-reclaim}

From v3.4.11, on an original PS5 or a Slim on firmware 13.60 only. The loader keeps about 1 GB of low memory reserved. Put a file named `lowmem_reclaim.txt` next to `cmdline.txt` on the boot partition, containing the single word `tmr`, and that memory becomes usable, except the small protected regions the loader reads at each wake:

```bash
echo tmr | sudo tee /boot/efi/lowmem_reclaim.txt
```

`free -g` should grow by about 1 GB after the next start. Delete the file to go back. It is not written or removed by the image, so it survives updates and rollbacks.

:::note[Experimental]
By Delta (#134), tested on one console. It does nothing on a PS5 Pro or on other firmware. If the console does not start with it, remove the file from the boot partition on a PC.
:::
