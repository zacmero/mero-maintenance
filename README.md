# mero-maintenance

Practical, field-tested system maintenance, disk recovery, and migration notes for Linux (Arch/ArchMerOS) and dual-boot Windows environments.

## Guides & Notes

- **[ArchMerOS Custom Boot Architecture — read first for recovery](guides/archmeros-custom-boot-architecture.md)**
  Source-grounded contract for the six custom GRUB entries, shared Windows ESP, dracut/NVIDIA/hibernate configuration, real backup filenames and the minimal firmware-first repair. See the [agent handoff](AGENTS.md).

- **[ArchMerOS UEFI Boot Incident & Conservative Recovery Runbook (2026-12-03)](guides/archmeros-uefi-boot-recovery-2026-12-03.md)**
  Active incident: Windows restored in UEFI mode, native Arch boot pending. Includes observed disk layout, custom GRUB history, read-only Windows/live USB inspection, NVRAM-only recovery and gated GRUB repair. Read this before attempting any boot repair.

- **[ArchMerOS UEFI Boot Recovery Runbook (2026-12-03)](guides/archmeros-uefi-boot-recovery-2026-12-03.md)** & **[ArchMerOS Custom Boot Architecture](guides/archmeros-custom-boot-architecture.md)**
  Incident diagnosis, Windows-native `Boot0001`/`BootNext` restoration, native UEFI ArchMerOS verification, permanent `BootOrder` restoration, and root-cause analysis after switching from BIOS/CSM to UEFI-only mode.

- **[Full Dual-Boot SSD Migration: Windows + WSL2 Shrink, Custom GRUB Arch Linux Clone & Old SSD Wipe](guides/ssd-migration-windows-wsl-arch-grub.md)**
  End-to-end walkthrough of:
  1. Recovering & cryptographically verifying (`rsync --checksum` + `sha256sum`) interrupted NTFS backups
  2. Reading ATA SMART health via UDisks2 D-Bus
  3. Shrinking & compacting a Windows WSL2 `ext4.vhdx` from Linux (`qemu-nbd`, `fstrim`, `qemu-img convert`, `e2fsck`)
  4. Shrinking a Windows NTFS partition from Arch Linux (`ntfsresize`, `parted`, `ntfsfix`)
  5. Live-cloning Arch Linux with a custom `40_custom` GRUB setup and loop-mounted `.ext4` workspace onto the freed space
  6. Safely wiping, discarding (`blkdiscard`), and bad-block testing (`badblocks`) the old SSD

- **[HDD Recovery Notes (2026-11-03)](HDD-recovery-notes.md)**
  Diagnosing an NTFS partition with bad-block warnings (`ntfs3` vs. `fuseblk` `-t ntfs`) and performing a verified `rsync` recovery before repair.

## Core Principles Used Here

- **Verify before deleting:** Every destructive cleanup or migration uses `rsync --checksum` + `sha256sum -c` (or read-only tree diffs) before removing source data.
- **Avoid UUID collisions on live clones:** Clone to a newly formatted `ext4` partition with a distinct UUID via `rsync -aAXH --numeric-ids` rather than `dd`, so both drives remain safely bootable side by side until cutover is verified.
- **Keep a working fallback until reboot-verified:** Only update EFI GRUB and wipe the old drive after booting into the new root and confirming all files, swap, and loop mounts work.
