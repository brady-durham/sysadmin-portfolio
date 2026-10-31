# Ticket 02: Ubuntu Won't Boot After an Interrupted Upgrade

**Status:** Resolved
**Date:** October 2026
**System:** Dell OptiPlex 7050, dual-boot Ubuntu and Windows 11 (NVMe SSD)

## Summary

An Ubuntu release upgrade was interrupted, and the PC had to be forced off after it froze. Afterward, every Ubuntu boot stopped at a BusyBox `(initramfs)` prompt. I repaired it from a live Ubuntu USB without reinstalling or losing any files.

![The (initramfs) prompt on every boot](01-initramfs.jpg)

## Symptoms

- The upgrade showed an error, and the system froze when I tried to report it.
- After a forced shutdown, Ubuntu stopped at `(initramfs)` on every boot.
- Both installed kernels (7.0.0-38 and 7.0.0-34) failed the same way.
- The keyboard stopped responding at the `(initramfs)` prompt.
- Windows on the same disk still booted normally.

## Troubleshooting

| Test | Result | What it ruled out |
| --- | --- | --- |
| Booted the older kernel | Same failure | A single bad kernel update |
| Booted Windows | Worked normally | Failed disk hardware |
| `lsblk -f` from a live USB | Ubuntu partition found (ext4) | Missing or damaged partition table |
| `fsck -f -y` on the Ubuntu partition | Found and fixed errors | Leftover file system damage |

## Root Cause

The interrupted upgrade left packages half-configured. When I ran `dpkg --configure -a`, it failed every time Ubuntu tried to build its startup files (the initrd images):

```
E: /usr/share/initramfs-tools/hooks/dhcpcd failed with return 1.
update-initramfs: failed for /boot/initrd.img-7.0.0-38-generic with 1.
```

Because the `dhcpcd` initramfs hook failed, no initrd images were created, so every boot dropped to the `(initramfs)` prompt. This hook is only needed for network booting, not a normal local boot.

## The Fix

I booted Ubuntu 24.04 from a Ventoy USB, chose **Try Ubuntu**, and repaired the installed system from a terminal.

![Booting the live USB](02-live-usb.jpg)

**1. Check and repair the file system**

```
sudo fsck -f -y /dev/nvme0n1p4
```

**2. Mount the installed system and enter it with chroot**

```
sudo mount /dev/nvme0n1p4 /mnt
sudo mount /dev/nvme0n1p1 /mnt/boot/efi
sudo mount --bind /dev /mnt/dev
sudo mount --bind /dev/pts /mnt/dev/pts
sudo mount --bind /proc /mnt/proc
sudo mount --bind /sys /mnt/sys
sudo mount --bind /run /mnt/run
sudo chroot /mnt
```

**3. Confirm internet access inside the chroot**

```
ping -c 3 8.8.8.8
ping -c 3 google.com
```

**4. Move the failing hook aside (kept as a backup), then finish configuring packages**

```
mv /usr/share/initramfs-tools/hooks/dhcpcd /root/dhcpcd-hook-backup
dpkg --configure -a
dpkg --audit
```

This time the initrd images built successfully, and GRUB regenerated with the Windows entry intact.

**5. Reboot and finish the upgrade from the repaired system**

```
sudo rm /var/crash/*
sudo apt update
sudo apt full-upgrade
```

![Ubuntu booting normally again](03-fixed.jpg)

## Result

Ubuntu boots normally again with all files intact. The upgrade completed and installed a newer kernel (7.0.0-42), which also built its startup files without errors.

## Lessons Learned

- **Test before assuming.** Booting Windows quickly showed the disk hardware was fine and narrowed the problem to Ubuntu itself.
- **Read the exact error.** The repeated `dhcpcd ... failed with return 1` line pointed straight to the root cause.
- **Make reversible changes.** I moved the failing hook to a backup location instead of deleting it.
- **Avoid forced shutdowns during upgrades** when possible, since they can leave packages half-configured and damage the file system.
- **Watch for small typos.** A missed `/proc` mount and a `/mt` instead
