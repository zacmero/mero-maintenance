# Source-grounded ArchMerOS boot architecture — read before recovery

The active incident is 2026-12-03, Windows now working under UEFI, native Arch unavailable. The source of truth for custom boot behavior is [ArchMerOS workstation boot contract](https://github.com/zacmero/ArchMerOS/blob/master/docs/workstation-boot-contract.md), based on actual scripts and their history, not a generic Arch setup. Read it first, alongside [incident runbook](archmeros-uefi-boot-recovery-2026-12-03.md) and [later SSD migration](ssd-migration-windows-wsl-arch-grub.md). This page clarifies and narrows recovery to the affected layer.

## Non-negotiable facts

- Patriot P210 1024GB GPT: partition 1 = shared 100 MB FAT32 ESP mounted at /boot/efi, p3 = Windows 300 GB, p5 = ArchMerOS ext4 645 GB, p6 = swap 8 GB. Old TEAM 240 GB root no longer exists in its former form; now MaltOS target. Never use old /dev/sdc1 or historical UUIDs.
- Expected native EFI file: \EFI\ArchMerOS\grubx64.efi; independent Windows file: \EFI\Microsoft\Boot\bootmgfw.efi. Linux config and kernels live on the ext4 root's /boot, not the ESP.
- Native UEFI registration, EFI executable, GRUB prefix/config, kernel/initramfs and graphics are separate layers. No GRUB menu has yet been observed in this incident. Start at the first layer, not NVIDIA or dracut.
- Earlier successful boot route is unverified (could have been Legacy); later migration used grub-install --no-nvram. Absence of Linux in firmware menu is not proof of erased GRUB. The current UEFI Windows session is the first reliable place to inspect EFI/firmware.
- The repository's config/grub/40_custom is **only a comment scaffold**, not a usable menu. The real installed file is generated dynamically from native root UUID, swap UUID, and optional Intel microcode. Do not copy the repo scaffold onto the installed system.

## Exact menu contract

| Hotkey | Entry | Kernel |
|---|---|---|
| a | ArchMerOS | linux |
| l | ArchMerOS LTS | linux-lts |
| s | ArchMerOS Safe Verbose | linux |
| v | ArchMerOS LTS Safe Verbose | linux-lts |
| p | Arch Plain Recovery | linux |
| b | Arch LTS Plain Recovery | linux-lts |

Each entry searches the native root by filesystem UUID, loads /boot/vmlinuz-<kernel> with root=UUID=<native root> rw, and loads /boot/initramfs-<kernel>.img (preceded by /boot/intel-ucode.img when present). Quiet args: usbcore.autosuspend=-1 quiet loglevel=3 systemd.show_status=false vt.global_cursor_default=0, plus resume=UUID=<current swap> when found. Safe verbose: usbcore.autosuspend=-1 systemd.show_status=true loglevel=4. Plain recovery: usbcore.autosuspend=-1 systemd.unit=multi-user.target nomodeset systemd.show_status=true loglevel=4. Preserve actual installed values if they differ; do not copy historical UUIDs.

40_custom mode 0755; 10_linux mode 0644 intentionally disabled. GRUB_DEFAULT=saved, four-second visible menu, gfxterm, DejaVuSansMono18.pf2, light-cyan/black and black/light-magenta; GRUB_THEME commented out. Preserve grubenv and any existing Windows chainloading (not part of the six tracked entries). grub-reboot only selects a menu entry after GRUB itself starts; it is not firmware BootNext.

The installed system uses dracut, /etc/kernel/install.conf layout=other and initrd_generator=dracut, ordinary /boot kernel/initramfs images for standard and LTS, separate fallback images, legacy NVIDIA 580xx Pascal driver and resume module for hibernation. Do not switch to mkinitcpio, BLS, UKI or systemd-boot. The NVIDIA profile appends flags to GRUB_CMDLINE_LINUX_DEFAULT, but the custom renderer emits literal command lines; inspect actual menu rather than assuming those flags propagate. No graphics/kernel repairs before GRUB is reached.

## Existing implementation: use as reference, not as emergency installer

- [Renderer](https://github.com/zacmero/ArchMerOS/blob/master/install/system/apply-bootloader-system.sh): overwrites menu/defaults/fonts/config, discovers root with findmnt and swap from /proc/swaps or fstab, disables 10_linux.
- [Shared ESP script](https://github.com/zacmero/ArchMerOS/blob/master/install/system/apply-bootloader-shared-esp-system.sh): mounts shared ESP, backs it up, rewrites fstab, invokes renderer, installs EFI GRUB, automatically adds --no-nvram in Legacy mode. Its first-FAT-device fallback is unsafe on a multi-disk emergency. It does NOT replace Microsoft bootmgfw.efi or set up generic fallback by default.
- [Full apply](https://github.com/zacmero/ArchMerOS/blob/master/install/system/apply-system.sh) automatically selects shared ESP and NVIDIA and also changes many unrelated system profiles. Do not run it during firmware recovery.

Native backups under /boot/grub/archmeros-backups/<timestamp>: grub.default.bak, 40_custom.bak, 10_linux.bak, grub.cfg.bak, and shared-esp/esp-backup/ if applicable. The March RECOVERY.md old disk mapping and old backup example names are superseded by current code and later migration. Compare backup UUIDs before using them. Existing external restic system snapshots may be on WONDERBOX/backup HD/ArchMerOS-restic, but availability is unknown and home/user data excluded. Never restore blindly or expose passwords.

## Fast agent decision

1. Elevated Windows: enumerate firmware and inspect shared ESP per runbook. If valid Arch entry exists, test it once; if absent but loader exists, restore registration (direct firmware file boot if available or native UEFI live USB and efibootmgr create-only / bootnext). Do NOT rebuild GRUB simply to create an entry.
2. For the bounded NVRAM-only operation, verify the actual ESP and exact loader, preserve current firmware state and back up ESP. No blanket full-root clone requirement if disk is healthy and no root or ESP files will be written. This narrower gate supersedes any implication in the original runbook that a full data copy is necessary for a firmware-only test. Keep the broader verified-backup gate before filesystem/EFI edits. If there are disk read errors, stop and prioritize preservation.
3. If loader starts but cannot find its prefix/config, inspect installed root and backups read-only (ro,noload), verify actual current root/swap UUID and compare old-root references. If GRUB menu appears but normal boot fails, try the existing p or b plain entry, not generic rebuilds. Account for possible hibernation before writable mounting or changing resume behavior.
4. Only when necessary, repair the Arch EFI executable or config from the verified native root. No broad deployment scripts, no automatic ESP selection, no Windows loader edits, no formatting, no partition changes. Stage/compare/check config before replacement; preserve exact custom selector and the existing boot data.
5. Verify native root on Patriot p5, swap p6, workspace mounts, six menu entries and both kernel paths. Verify Windows independently. Record actual observed failure and repair; do not declare success without native reboot.

WSL is an orchestration environment, not the native installed root. Do not attach the running Windows disk through WSL, offline it, or hand it to QEMU. If direct firmware access or UEFI rescue media is unavailable, report the minimum unavoidable physical intervention. Reboot only with an arranged way to resume agent work.

No machine commands were executed by the remote documentation author; the actual firmware list, EFI file presence and native filesystem remain unverified.
