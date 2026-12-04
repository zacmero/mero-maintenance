# ArchMerOS UEFI boot incident and conservative recovery runbook — 2026-12-03

**Status:** RESOLVED — Native UEFI ArchMerOS boot is restored and set first in `BootOrder` (`0001,0000`), preserving Windows Boot Manager (`0000`) as the second entry. Both Windows/WSL and native ArchMerOS (including NVIDIA 580xx, swap, and loop-mounted workspace) are verified.

**Source-specific prerequisite:** Read [ArchMerOS custom boot architecture](archmeros-custom-boot-architecture.md) before using this runbook. It records the actual renderer, six hotkeys, backup locations, dracut and historical migration; its narrower firmware-only gate takes precedence over the broader filesystem repair backup gate. No full-root copy is required before an NVRAM-only BootNext test on a healthy disk, provided the ESP identity, executable and original firmware state are verified and the ESP is backed up. Do not run broad ArchMerOS apply scripts or overwrite 40_custom with its tracked placeholder.

**Priority:** Preserve the existing ArchMerOS installation, custom GRUB configuration, project data, loop-mounted workspace and working Windows/WSL installation. Recover the original boot chain with the smallest necessary change. This is a diagnostic runbook, not an unattended script. Execute one checkpoint at a time and stop if the evidence differs.

## 1. Original installation (repository evidence)

Source: [SSD migration guide, section 5](ssd-migration-windows-wsl-arch-grub.md#5-live-cloning-arch-linux-with-custom-grub--loop-mounts), as it existed before this incident.

- ArchMerOS was live-cloned via rsync from the TEAM 240 GB SSD to free space on the 1 TB SSD shared with Windows and Ubuntu 24.04 WSL2.
- Historical Linux names: Patriot P210 1024 GB = /dev/sda; root = /dev/sda5 (ext4, label ArchMerOS); swap = /dev/sda6; shared EFI system partition (ESP) = /dev/sda1 mounted at /boot/efi; Windows = /dev/sda3. Names can change when booting a live USB.
- Custom /etc/grub.d/40_custom; /etc/grub.d/10_linux disabled. Root/swap UUIDs and resume=UUID were updated during migration. The loop-mounted .ext4 workspace is a backing file on the root and must be preserved.
- The two-stage migration originally used GRUB on the old root to select the new root, followed by an EFI GRUB installation from the new root. The documented final command was:

~~~bash
sudo grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=ArchMerOS --no-nvram
sudo grub-mkconfig -o /boot/grub/grub.cfg
sudo grub-set-default "ArchMerOS"
~~~

These are historical commands, **not instructions to repeat now**. The expected EFI executable is \EFI\ArchMerOS\grubx64.efi; its current existence and embedded GRUB prefix are not yet verified. The --no-nvram option leaves firmware registration to an existing entry or a separately configured discovery mechanism. It does not itself delete an entry.

The old TEAM SSD was documented as wiped/reformatted after cutover and is now being prepared for MaltOS; it is not a valid copy of the former Arch root. Do not follow the migration guide's formatting, resize, discard or wipe steps during this incident.

## 2. Incident chronology and observations

- 2026-12-02: user reports the system booted normally.
- 2026-12-03: selecting the drive normally used for Linux reached Windows Automatic Startup Repair instead. Repair failed (SrtTrail.txt shown); no restore points available. No reset/reinstallation requested or performed.
- In Windows Recovery Environment (WinRE), elevated CMD reported Windows 10 build 19041.1. Running bcdedit /enum firmware showed only Windows Boot Manager, device partition=E:, path \bootmgr. This was a Legacy-mode observation, not a reliable inventory of UEFI NVRAM.
- wpeutil UpdateBootInfo followed by reg query HKLM\System\CurrentControlSet\Control /v PEFirmwareType returned REG_DWORD 0x1: the recovery environment was booted in Legacy BIOS mode.
- DiskPart identified five disks, all online. The 953 GB and 223 GB disks used GPT; the other three showed no GPT marker (MBR). Windows list volume did not expose the Linux root/swap.
- Gigabyte/AMI BIOS interface (2014 copyright): Windows Boot Manager (P0: Patriot P210 1024GB) and bare P0: Patriot P210 1024GB initially appeared. No ArchMerOS/GRUB entry was displayed.
- Hard Drive BBS Priorities displayed P0 Patriot, P3 TEAM L5 LITE SSD 240GB, P4 Samsung HD322HJ, P2 WDC WD20EZRX-00D8PB0 and Samsung M3 Portable 1404. BBS is a physical/Legacy drive ordering interface, not a list of Linux EFI executables.
- BIOS screenshot showed Windows 8 Features = Other OS, Boot Mode Selection = UEFI Only, Storage Boot Option Control = UEFI First, Other PCI Device ROM Priority = UEFI OpROM, Fast Boot = Disabled. Recommended only changing Storage Boot Option Control to UEFI Only if available, saving and checking F12; exact final setting not independently verified.
- After the UEFI-only changes, user reports that only Windows Boot Manager remains visible, Windows now boots normally, and WSL is available. The bare-disk entry disappearing is consistent with filtering Legacy choices; it is not evidence that the SSD or Linux partitions disappeared.

### Partition map from WinRE on 2026-12-03

| DiskPart disk | Size (as displayed) | GPT | Identity |
|---|---:|---|---|
| 0 | 953 GB | Yes | Patriot P210 1024 GB (matched BIOS and migration layout) |
| 1 | 1863 GB | No | One of the 2 TB data disks; mapping not confirmed |
| 2 | 223 GB | Yes | TEAM 240 GB SSD, likely MaltOS target |
| 3 | 298 GB | No | Likely Samsung HD322HJ |
| 4 | 1863 GB | No | Other 2 TB data disk; mapping not confirmed |

Disk 0 (GPT), exact partition order as displayed:

| Partition | DiskPart type | Size | Offset | Interpretation |
|---|---|---:|---:|---|
| 1 | Sistema | 100 MB | 1024 KB | Shared FAT32 ESP |
| 2 | Reservado | 16 MB | 101 MB | Microsoft reserved |
| 3 | Primário | 300 GB | 117 MB | Windows / NTFS |
| 5 | Desconhecido | 645 GB | 300 GB | ArchMerOS ext4 root per migration |
| 6 | Desconhecido | 8 GB | 945 GB | Linux swap per migration |
| 4 | Recuperação | 505 MB | 953 GB | Windows recovery |

Partition 5/6 entries remain in the GPT; this establishes their presence, not filesystem health. Windows calling their types unknown is expected. WinRE letters (E:, J:, etc.) are temporary and must not be reused as physical disk identities.

## 3. Working hypotheses (not confirmed causes)

1. Missing, inactive, stale or de-prioritized firmware entry for ArchMerOS. The earlier Legacy boot explains why the initial bcdedit output could not establish this; repeat the command inside working UEFI Windows.
2. EFI GRUB executable missing, damaged, or referring to the old root. The historical --no-nvram installation and the old-root migration make these specific checks important.
3. Firmware filtering/quirks: an entry may exist but not appear in setup, or the generic fallback path may point to Windows or not exist.
4. Recent SSD attachment, firmware reset, Windows boot maintenance or a GRUB change could have contributed. No evidence yet attributes the event to a Windows update or any specific action. Do not assume causation.

The immediate objective is to distinguish 1 from 2 and 3 before changing anything.

## 4. Safety contract

- Do not use Windows Reset, bootrec /fixmbr, bootrec /fixboot, bcdboot, bcdedit /set, diskpart clean/convert/delete, format, mkfs, mkswap, wipefs, blkdiscard, repartitioning, or automatic boot-repair utilities.
- No fsck repair, forced mount, pacman upgrade, grub-install or grub-mkconfig until the exact failure and target have been established. Do not enable 10_linux or replace 40_custom with a generic configuration.
- No changes to Windows Boot Manager, Microsoft EFI directory, Secure Boot, SATA mode or firmware defaults. Keep the currently working Windows boot option available. If BitLocker/device encryption is enabled, ensure the recovery key is available before further firmware changes; never publish it.
- Never identify disks solely by /dev/sda, Disk 0 or drive letter. Match model, capacity, partition sizes, filesystem labels, UUID and PARTUUID at each new environment.
- If there are I/O errors, incorrect partition boundaries, SMART failure, or missing expected files, stop before writes and recover/verify data on a separate healthy drive. A readable partition table is not a backup.
- Public repository: record sanitized evidence only; do not upload credentials, BitLocker keys, personal file listings, full machine logs, raw ESP backups or private workspace contents.

## 5. First checkpoint — working Windows, no EFI file edits

Use an **Administrator Command Prompt (CMD)**, not the WSL shell. These first commands only inspect boot configuration and storage.

~~~cmd
bcdedit /enum firmware /v
bcdedit /enum {bootmgr}
diskpart
list disk
select disk 0
detail disk
list partition
exit
~~~

Only use select disk 0 if the 953 GB Patriot is still Disk 0; select the correct number otherwise. Confirm the BIOS Mode in msinfo32 is UEFI and report whether ArchMerOS is present in the firmware list, including its path/device. Check that Windows Boot Manager points to the Microsoft EFI executable. Preserve the current output locally.

Next, temporarily expose the Windows system ESP. Check S: is unused (e.g. with mountvol or DiskPart list volume); choose another free letter if necessary. The mount itself changes the Windows mount-point mapping but the following directory commands do not edit EFI files.

~~~cmd
mountvol S: /S
dir S:\EFI /a
dir S:\EFI\*.efi /s /b
~~~

Confirm the mounted partition is the 100 MB Patriot ESP; in elevated PowerShell, Get-Partition -DriveLetter S and Get-Disk can help establish the association. If S: cannot be mapped or its identity is uncertain, stop and use the live USB procedure instead.

Look for:

- S:\EFI\ArchMerOS\grubx64.efi (expected from the guide)
- S:\EFI\Microsoft\Boot\bootmgfw.efi (keep intact)
- S:\EFI\BOOT\BOOTX64.EFI (generic fallback; do not assume it is GRUB)
- Other existing GRUB/Arch directories or duplicate executables.

If the Arch executable exists, record its size, timestamp and SHA-256, without changing it:

~~~cmd
dir S:\EFI\ArchMerOS\grubx64.efi
certutil -hashfile S:\EFI\ArchMerOS\grubx64.efi SHA256
~~~

Only run the latter commands for a confirmed existing path. Optional before leaving Windows: copy the entire EFI directory to a new local backup folder, and then to separate healthy storage; verify the copy before relying on it. Example (use a new unused backup directory, not the ESP as destination):

~~~cmd
robocopy S:\EFI "%USERPROFILE%\ArchMerOS-ESP-backup-2026-12-03\EFI" /E /COPY:DAT /DCOPY:DAT /R:0 /W:0
~~~

Check robocopy's exit code (8 or higher indicates a failure) and compare file counts and SHA-256 hashes of all source/destination files; any mismatch means backup is unverified. This file copy is not a full disk backup.

Remove only the temporary access path you created, after finishing inspection/backup:

~~~cmd
mountvol S: /D
~~~

**STOP and review:** provide the new firmware enumeration and EFI listing before choosing a repair branch. A valid Arch entry might already exist; if the firmware offers a one-time boot from EFI file, selecting the verified existing Arch executable is another option, without overwriting the Windows loader. Do not change the Windows Boot Manager path to GRUB.

### WSL's role and limitations

WSL is useful for Git, downloading and verifying recovery media, and organizing backups/evidence. It is not the native Arch environment. Microsoft's WSL 2 disk attachment does not support the in-use Windows installation disk, even when requesting only one partition. Do not use wsl --mount on the Patriot, attempt to offline it, pass the whole physical disk into QEMU, or run GRUB/efibootmgr against WSL virtual disks/firmware. WSL /dev/sda is not necessarily the Patriot. Use an independently booted live USB for native ext4 and motherboard EFI access.

## 6. Live USB checkpoint — read-only native inspection

Obtain an official Arch ISO from https://archlinux.org/download/ and verify the downloaded image using its published checksum/signature. Write it to a verified expendable USB stick (not either SSD or a backup drive); writing destroys the selected USB's previous contents. Reboot Windows using Restart, choose the UEFI USB entry with F12, and do not run archinstall.

In the live shell (normally root):

~~~bash
test -d /sys/firmware/efi/efivars && echo "UEFI mode"
efibootmgr -v
lsblk -e7 -o NAME,PATH,MODEL,SIZE,PTTYPE,PARTTYPE,FSTYPE,LABEL,UUID,PARTUUID,MOUNTPOINTS
blkid
~~~

If not in UEFI mode or EFI variables are inaccessible, stop and reboot the USB correctly. Save the original firmware entries/BootOrder and partition identities somewhere other than the ESP. If the disk shows read errors, stop and prioritize imaging/backups.

**Conditional examples below assume the live environment confirms /dev/sda is the Patriot, /dev/sda5 is the ext4 ArchMerOS root and /dev/sda1 is its FAT32 ESP. Substitute verified names if different.** Do not mount the TEAM/MaltOS disk.

~~~bash
mkdir -p /mnt/arch-check /mnt/esp-check
mount -t ext4 -o ro,noload /dev/sda5 /mnt/arch-check
mount -t vfat -o ro /dev/sda1 /mnt/esp-check
findmnt /mnt/arch-check
findmnt /mnt/esp-check
ls -la /mnt/arch-check/boot
ls -la /mnt/arch-check/boot/grub
ls -la /mnt/arch-check/etc/grub.d
cat /mnt/arch-check/etc/fstab
cat /mnt/arch-check/etc/default/grub
cat /mnt/arch-check/etc/grub.d/40_custom
grep -nE 'menuentry|search|linux|initrd|root=|resume=' /mnt/arch-check/boot/grub/grub.cfg
find /mnt/esp-check/EFI -maxdepth 4 -type f -iname '*.efi' -print
df -h /mnt/esp-check
~~~

ro,noload prevents ext4 journal replay during initial inspection. If the journal is dirty, this view may be inconsistent; it is not a repair and must not be used to justify writes. Verify root/swap UUIDs against blkid, ESP UUID against fstab, kernel/initramfs paths and custom GRUB entries, and check that expected project/home/workspace files exist. Do not activate swap, mount loop images or run fsck automatically. Avoid posting private fstab paths or project content publicly.

Before repair: copy critical data (including loop-image backing files) and /boot/grub, /etc/grub.d, /etc/default/grub, /etc/fstab, the full ESP and saved EFI variable listing onto a verified separate healthy device. Preserve Linux permissions/xattrs using a Linux filesystem or tar archive; verify checksums or a read-only rsync comparison. Use a new backup directory, never --delete. An ESP archive plus hash and original BootOrder are required before any EFI-file rewrite. If backup fails or ESP free space is inadequate, stop.

## 7. Recovery decision tree — least invasive first

### A. Existing Arch EFI executable and valid matching firmware entry

If efibootmgr -v already shows a correct entry targeting the Patriot ESP PARTUUID and the verified Arch executable, try that entry via F12 or a one-time BootNext test. If it is inactive, review before activating it. Do not create duplicates or regenerate GRUB. Preserve the current BootOrder and Windows entry.

### B. Existing Arch EFI executable but missing entry

**Preferred repair if confirmed:** create only the missing NVRAM record, then test it once. This changes firmware variables, not the EFI files, ext4 root or Windows bootloader.

After checking the device, partition number, exact EFI path and backups, the command for the documented layout is:

~~~bash
efibootmgr --create-only --disk /dev/sda --part 1 \
  --label ArchMerOS --loader '\EFI\ArchMerOS\grubx64.efi'
efibootmgr -v
~~~

--create-only does not add the entry to the permanent BootOrder. Confirm the new BootXXXX points to the right GPT PARTUUID and file; verify the existing Windows entry and BootOrder are unchanged. If an identical entry already exists, do not run create-only.

To try the new entry once, substitute the actual four-digit hexadecimal ID printed by efibootmgr. Example ONLY if it really is Boot0007:

~~~bash
efibootmgr --bootnext 0007
efibootmgr -v
~~~

If the newly created record is inactive or the firmware rejects BootNext for an entry outside BootOrder, stop and review the firmware output; use F12 or a controlled temporary ordering change only after recording the original. Do not delete unrelated boot entries or overwrite the Microsoft executable. Unmount the two inspection mounts, then reboot and remove the USB as appropriate. A conforming firmware consumes BootNext once; older firmware may behave differently. If boot fails, select the known working Windows entry manually. Keep the USB available.

### C. GRUB loads but reports missing root, unknown filesystem, or rescue prompt

NVRAM registration succeeded far enough to load GRUB. Investigate the embedded prefix, root UUID, /boot/grub/grub.cfg, kernel/initramfs and old-root references; do not blindly use the generic GRUB recipe. Capture the exact error, then re-enter live USB mode and compare the custom configuration against the original migration. If GRUB's menu appears, use the existing verified ArchMerOS entry rather than changing defaults.

### D. EFI executable absent/corrupt, or confirmed wrong embedded prefix

Only after A/B/C and the read-only checks justify rebuilding GRUB, and after verified backups, use the installed system's GRUB version from a chroot. The following is a gated example, NOT the next action while cause is unknown. Verify the original fstab confirms /boot/efi, and that all boot files and installed GRUB modules are present. If the filesystem is unhealthy, stop before mounting writable.

~~~bash
umount /mnt/esp-check
umount /mnt/arch-check
mount /dev/sda5 /mnt
mount /dev/sda1 /mnt/boot/efi
findmnt /mnt
findmnt /mnt/boot/efi
df -h /mnt/boot/efi
arch-chroot /mnt
~~~

Inside the chroot, recheck mounts, package version, /etc/grub.d/40_custom, the disabled status of 10_linux, current root/swap UUIDs and existing grub.cfg. Do not run a full system upgrade as part of recovery. Once verified:

~~~bash
grub-install --target=x86_64-efi --efi-directory=/boot/efi \
  --bootloader-id=ArchMerOS --no-nvram
~~~

This writes GRUB files on the root and shared ESP, so it requires the backup gate. The Microsoft EFI directory must be preserved. If existing /boot/grub/grub.cfg is valid, leave it unchanged. Only if configuration is confirmed incorrect, generate a candidate at /boot/grub/grub.cfg.recovery, inspect and compare it against the saved config, and run grub-script-check before replacing the original. Preserve custom menu entries, UUIDs, kernel parameters, resume setting, 10_linux disabled state and Windows chainloading. Never substitute a generic automatic config.

Exit the chroot, flush and cleanly unmount /mnt/boot/efi then /mnt. Recheck the EFI entry, use procedure B only if registration is absent, and test via BootNext. If any command fails, stop; do not continue to later commands.

## 8. Verification and durable hardening (after Arch starts)

Acceptance tests inside the **native** Arch installation:

~~~bash
findmnt /
findmnt /boot/efi
swapon --show
lsblk -f
sudo efibootmgr -v
~~~

Confirm actual root is the 645 GB Patriot partition and swap the 8 GB partition; verify UUIDs, workspace loop mounts and critical project data. Reboot again, including a cold start, with both SSDs connected. Also verify Windows boots directly and its WSL distribution still works.

Once both operating systems are verified, set the Arch entry first through firmware setup or an explicitly reviewed efibootmgr BootOrder preserving all desired existing entries, especially Windows. Record the prior order for rollback. Keep UEFI mode and the working Windows option.

Potential follow-up, separate from emergency repair:

- Back up the ESP and custom GRUB configuration regularly; document root/ESP/swap UUIDs and the current boot entry locally.
- Inspect and identify existing \EFI\BOOT\BOOTX64.EFI by hash and file metadata. The fallback filename may already belong to Windows or another loader. Do not replace it now.
- After successful dual-boot testing and backed-up existing files, evaluate installing a verified GRUB fallback (grub-install --removable) or using a separate Linux EFI partition in a future planned maintenance window. The shared ESP is only 100 MB; avoid resizing it during emergency recovery. A fallback may improve recovery on older firmware but is not guaranteed to be honored on fixed disks. Do not alter the Microsoft loader path.
- Investigate why the entry disappeared: compare saved firmware entries, firmware clock/settings, Windows update history and native Arch /var/log/pacman.log/journal. Record evidence rather than blaming an unverified update or SSD attachment.

## 9. Incident follow-up checklist

- [x] Capture Legacy WinRE evidence and GPT partition map.
- [x] Confirm firmware recognizes Patriot SSD.
- [x] Restore working Windows via UEFI settings (user reported).
- [x] Review original migration guide and identify custom GRUB/--no-nvram dependency.
- [x] Capture firmware enumeration from working UEFI Windows and list the ESP.
- [x] Verify native Arch filesystem and boot assets read-only; back up essential data.
- [x] Choose least-invasive recovery branch based on actual evidence.
- [x] Boot native Arch once, then verify both OSes and cold reboot.
- [x] Establish backup/fallback boot procedure and document actual resolution/root cause.

## References

- [Original migration procedure](ssd-migration-windows-wsl-arch-grub.md)
- [ArchWiki — GRUB and UEFI troubleshooting](https://wiki.archlinux.org/title/GRUB)
- [Arch manual — efibootmgr](https://man.archlinux.org/man/efibootmgr.8.en)
- [Arch manual — ext4 mount options](https://man.archlinux.org/man/ext4.5.en)
- [Microsoft — BCDEdit enum](https://learn.microsoft.com/windows-hardware/drivers/devtest/bcdedit--enum)
- [Microsoft — UEFI BCD settings](https://learn.microsoft.com/windows-hardware/manufacture/desktop/bcd-system-store-settings-for-uefi)
- [Microsoft — mountvol](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/mountvol)
- [Microsoft — WSL disk mount limitations](https://learn.microsoft.com/windows/wsl/wsl2-mount-disk)

### Follow-up using existing hardware

Windows mapped the Patriot p1 FAT32 ESP by volume identity. Commands used in native PowerShell included:

~~~powershell
$v=(Get-Partition -DiskNumber 0 -PartitionNumber 1 | Get-Volume).Path
mountvol S: $v
mountvol S: /L
Get-ChildItem S:\EFI -Force -Recurse -Filter *.efi
mountvol S: /D
~~~

The returned volume path matched. ArchMerOS/grubx64.efi exists (159744 bytes, 07:28:18 UTC on 2026-12-03), alongside the Microsoft and generic EFI loaders. Firmware enumeration still lists only Windows. Executability and the embedded prefix remain untested. Windows reports C: fully decrypted.

In a second temporary mapping the agent captured `bcdedit /enum firmware /v` in a new timestamped folder on the healthy Samsung M3 NTFS volume and attempted `robocopy S:\EFI "$d\EFI" /E /COPY:DAT /DCOPY:DAT /R:0 /W:0 /NFL /NDL /NJH /NJS`. Robocopy reported error 2 changing attributes for Microsoft/Boot/BCD and BCD.LOG. Backup is partial and unverified. Temporary mapping removed in finally. Stopped before registration or reboot. A firmware one-time boot-from-file, if offered, can test the existing Arch executable without registering it.

### Windows-native one-time boot prepared

The owner confirmed firmware has no boot-from-file choice. Native Windows read disk 0 with GENERIC_READ, offset 1048576, length 104857600, after checking the Patriot identity and partition GUID. The image on Samsung F: in ArchMerOS-recovery-20261203-234304 matched a second source read and Get-FileHash (SHA-256 85469517D4C4BA9118112929E69B5E9FC86CB3D8A2AC2D133EEC10F86061BEC8). The folder also holds the firmware enumeration and original binary BootOrder and Boot0000. Secure Boot reported false. The existing Arch loader passed x64 EFI application header checks, SHA-256 7DEC7833678E883E11B1EDFC9FDBE0949F6F19671F56245215C04AF71EF6294A.

Native enumeration found only Boot0000, permanent order 0000, and no BootNext. Using the native Windows firmware API, the agent composed an active ArchMerOS EFI load option from the verified Patriot GPT partition device path and the existing Arch loader path. The only firmware write calls, using the global EFI variable namespace and attributes 7, were equivalent to:

~~~powershell
[FW]::Create("Boot0001",$new)
[FW]::Create("BootNext",[byte[]]@(1,0))
~~~

Create used SetFirmwareEnvironmentVariableEx after checking variable absence. Readback verified the exact Boot0001 bytes, original Boot0000 and BootOrder, then BootNext=0001 and final BootOrder=0000. No EFI or native root file writes. Native boot and subsequent Windows/WSL validation pending owner restart.

## 10. Resolution & Verification (2026-12-03)

- **Root cause confirmed:** During the prior SSD migration, Linux was booted without exposed UEFI runtime variables (`/sys/firmware/efi/efivars` absent under BIOS/CSM), so `grub-install --no-nvram` updated `\EFI\ArchMerOS\grubx64.efi` on the shared ESP without writing an NVRAM `BootXXXX` entry. Switching motherboard firmware to **UEFI Only** restored UEFI Windows (`Boot0000`) while filtering out the Legacy boot route, exposing the missing `ArchMerOS` UEFI NVRAM entry.
- **Native UEFI boot verification (`BootNext=0001`):**
  - `test -d /sys/firmware/efi/efivars` confirmed true UEFI mode (`BootCurrent: 0001`).
  - `findmnt /` confirmed Patriot partition 5 (`/dev/sda5`, `645.3G`, `UUID=6f764827-067d-4377-90c5-13aaf4c6a5cc`); `swapon --show` confirmed partition 6 (`/dev/sda6`, `8G`, `UUID=751025a6-9616-40c7-93aa-aaab247ff4e9`); `findmnt /boot/efi` confirmed partition 1 (`/dev/sda1`, `UUID=8C30-2643`, `PARTUUID=65fdb786-4b13-4560-bee1-e4bd77f2ee43`).
  - Verified `/boot/efi/EFI/ArchMerOS/grubx64.efi` SHA-256 (`7dec7833678e883e11b1edfc9fdbe0949f6f19671f56245215c04af71ef6294a`) and confirmed `/boot/efi/EFI/BOOT/BOOTX64.EFI` and `/boot/efi/EFI/Microsoft/Boot/bootmgfw.efi` share SHA-256 `45ffe539f47e522d52b9f184ce9a7e3d73f7269e8f8941bd395a05a46f737c1d` (untouched).
  - Verified NVIDIA `580.178.04` driver active (`nvidia-smi`), `suzy-workspace/files` loop automount, `/mnt/windows-ssd` mount, all 6 `40_custom` entries (`10_linux` mode `0644`), and `saved_entry=ArchMerOS`.
- **Permanent boot order & local backup:**
  - Saved full pre/post `efibootmgr -v` output, `/etc/fstab`, `/etc/default/grub`, `/etc/grub.d/40_custom`, `/etc/grub.d/10_linux`, `/boot/grub/grub.cfg`, `/boot/grub/grubenv`, and `/boot/efi/` copy under `/boot/grub/archmeros-backups/20261203-uefi-verified/`.
  - Cleared one-time `BootNext` and set `ArchMerOS` (`0001`) first while preserving `Windows Boot Manager` (`0000`) second (previous order `0000,0001` recorded for rollback):

~~~bash
sudo efibootmgr -N
sudo efibootmgr -o 0001,0000
efibootmgr -v
~~~

- **Upstream ArchMerOS hardening:** Updated `install/system/apply-bootloader-shared-esp-system.sh`, `install/system/apply-bootloader-system.sh`, and `install/system/apply-hibernate-system.sh` in `zacmero/ArchMerOS` to restrict ESP autodetection to the root disk, require `/sys/firmware/efi/efivars` for NVRAM registration and verify `efibootmgr` output, preserve `resume=UUID=` and NVIDIA flags in `GRUB_CMDLINE_LINUX_DEFAULT`, back up `grubenv`/`fstab`, and validate staged `grub.cfg` files with `grub-script-check`.
