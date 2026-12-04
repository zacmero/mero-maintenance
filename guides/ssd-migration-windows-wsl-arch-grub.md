# Dual-Boot SSD Migration: Shrinking Windows + WSL2, Live-Cloning Arch Linux (Custom GRUB), and Wiping the Old SSD

This guide documents a complete real-world migration from a smaller Linux SSD (`240 GB`) onto newly freed space on a larger `1 TB` SSD shared with Windows + WSL2, using **zero-data-loss verification** at every step.

> **Environment context:** Arch Linux (`ArchMerOS`, custom `/etc/grub.d/40_custom` with `10_linux` disabled) + Windows + WSL2 (Ubuntu 24.04 `ext4.vhdx`) sharing a `1 TB` SATA SSD (`/dev/sda`), migrating Linux off a `240 GB` SATA SSD (`/dev/sdc`) with an external `2 TB` NTFS USB drive for temporary backups.

---

## 1. Recovering & Verifying Interrupted NTFS Backups

When moving large folders to an external NTFS drive via a GUI file manager, transfers can fail mid-way and leave fragmented directories. Common causes on Linux `ntfs3`:
- **Read-only (`0555`) directory permissions** inherited from Windows attributes, which allow copying files out but fail when deleting the source directory.
- **Truncated partial files** left at the destination after an aborted transfer.

### Solution: `rsync --checksum` + `sha256sum`

Instead of trusting file sizes or timestamps, use `rsync` with `--checksum` (note: do **not** use `-L` / `--copy-links` if your folders contain nested or looping symlinks):

```bash
# 1. Dry-run with checksums to see what is missing or truncated
rsync -avhn --itemize-changes --checksum "/path/to/source/" "/path/to/dest/"

# 2. Sync missing or mismatched files and flush USB write buffers
rsync -avh --checksum "/path/to/source/" "/path/to/dest/" && sync

# 3. Verify every source file byte-for-byte against the destination
cd "/path/to/source"
find . -type f -print0 | xargs -0 sha256sum > /tmp/src_sha256.txt
cd "/path/to/dest"
sha256sum -c --quiet /tmp/src_sha256.txt && echo "ALL MATCH: $(wc -l < /tmp/src_sha256.txt)"
rm -f /tmp/src_sha256.txt

# 4. Only after verification passes, fix read-only permissions and remove source contents
chmod -R u+w "/path/to/source/"
find "/path/to/source/" -mindepth 1 -delete
```

> **Tip on symlink loops:** If `find -L` reports a `File system loop detected` warning, use plain `find` (without `-L`) and plain `rsync -a` (which preserves symlinks without dereferencing them).

---

## 2. Checking SSD Health via UDisks2 (No `smartctl` Root Needed)

Before shrinking or migrating onto an SSD, inspect its ATA SMART health:

```bash
# Identify drives
lsblk -d -o NAME,MODEL,SIZE,TRAN,ROTA

# Query UDisks2 drive summary
udisksctl info -b /dev/sda
udisksctl info -d <DRIVE_ID_FROM_ABOVE>

# Fetch full SMART attribute table via D-Bus
gdbus call --system \
  --dest org.freedesktop.UDisks2 \
  --object-path /org/freedesktop/UDisks2/drives/<DRIVE_ID> \
  --method org.freedesktop.UDisks2.Drive.Ata.SmartGetAttributes "{}"
```

Key attributes to verify: `SmartFailing: false`, `SmartNumBadSectors: 0`, `reallocated-sector-count` (`0x05`) = `0`, `current-pending-sector` (`0xc5`) = `0`, `offline-uncorrectable` (`0xc6`) = `0`, `udma-crc-error-count` (`0xc7`) = `0`, and `endurance-remaining` (`0xe8`).

---

## 3. Shrinking a Windows WSL2 `ext4.vhdx` From Linux

WSL2 stores its Linux root inside a dynamic VHDX file (typically `Users/<user>/AppData/Local/Packages/<Distro>/LocalState/ext4.vhdx`). Even if you delete files inside WSL, the `.vhdx` file on Windows does not shrink automatically.

You can trim and compact it completely from Linux using `qemu-nbd` and `qemu-img`:

```bash
VHDX="/mnt/windows-ssd/Users/<user>/AppData/Local/Packages/<Distro>/LocalState/ext4.vhdx"

# 1. Load NBD kernel module and attach the VHDX
sudo modprobe nbd max_part=8
sudo qemu-nbd --connect=/dev/nbd0 "$VHDX"
sleep 1

# 2. Mount with discard, inspect/clean unused files, and run fstrim
sudo mkdir -p /tmp/wsl_mnt
sudo mount -o discard /dev/nbd0 /tmp/wsl_mnt
df -h /tmp/wsl_mnt
sudo fstrim -v /tmp/wsl_mnt

# 3. Unmount and disconnect
sudo umount /tmp/wsl_mnt
sudo rmdir /tmp/wsl_mnt
sudo qemu-nbd --disconnect /dev/nbd0

# 4. Compact into a new dynamic VHDX (matching cluster_size, e.g. 1048576)
qemu-img convert -O vhdx -o subformat=dynamic,block_size=1048576 "$VHDX" "${VHDX}.compacted"

# 5. Verify image & ext4 integrity before replacing the original
qemu-img check "${VHDX}.compacted"
sudo qemu-nbd --connect=/dev/nbd0 --read-only "${VHDX}.compacted"
sleep 1
sudo e2fsck -f -n /dev/nbd0
sudo qemu-nbd --disconnect /dev/nbd0

mv -f "${VHDX}.compacted" "$VHDX"
```

*(In this migration, `ext4.vhdx` dropped from `111.3 GiB` to `59.6 GiB` without touching Windows.)*

---

## 4. Shrinking the Windows NTFS Partition From Arch Linux

### Prerequisites
On Arch Linux, `ntfsresize` lives in `ntfsprogs` (and requires `libntfs-3g`):

```bash
sudo pacman -S --needed ntfs-3g ntfsprogs libntfs-3g
```

Ensure Windows was cleanly shut down (no hibernation / Fast Startup) and unmount the partition:

```bash
sudo umount /mnt/windows-ssd
```

### Dry-Run, Resize NTFS, Shrink GPT Partition

```bash
# 1. Check current volume info and run a dry-run shrink
sudo ntfsresize -i /dev/sda3
sudo ntfsresize -n -s 300G /dev/sda3

# 2. Perform the actual NTFS shrink
sudo ntfsresize -s 300G /dev/sda3

# 3. Shrink the GPT partition to match (using exact 1 MiB-aligned sectors)
# Example: start=239616s, 300 GiB = 629145600 sectors -> end = 629385215s
sudo parted ---pretend-input-tty /dev/sda resizepart 3 629385215s
sudo partprobe /dev/sda
```

### About the NTFS Dirty Flag After `ntfsresize`
`ntfsresize` intentionally sets the NTFS dirty bit so Windows runs `chkdsk` on next boot. Until that flag is cleared:
- Linux `ntfs3` will refuse to mount normally (`volume is dirty and "force" flag is not set!`).
- **Recommended:** Boot Windows once so `chkdsk` verifies the resized volume.
- If the flag remains set after a clean Windows boot, you can clear it with `sudo ntfsfix -d /dev/sda3`.
- **Note for `fstab` `x-systemd.automount`:** File managers like Thunar may fail to mount the drive from their "Devices" sidebar because `udisks2` defers to `systemd` automount; navigate directly to `/mnt/windows-ssd` instead.

---

## 5. Live-Cloning Arch Linux (With Custom GRUB & Loop Mounts)

### Why `rsync` Beats `dd`
- **No UUID collision:** Both the old SSD and the new partition have distinct UUIDs, so both can stay connected and bootable simultaneously.
- **Copies only used data:** Faster than block-cloning empty space, and formats the target `ext4` natively to the new partition size.

### Step 1: Create & Format the New Partitions

```bash
# Example: 645.3 GiB ext4 root (/dev/sda5) + 8 GiB swap (/dev/sda6)
sudo parted -s /dev/sda mkpart "ArchMerOS" ext4 629385216s 1982595071s
sudo parted -s /dev/sda mkpart "swap" linux-swap 1982595072s 1999372287s
sudo partprobe /dev/sda

sudo mkfs.ext4 -F -L ArchMerOS /dev/sda5
sudo mkswap -L swap /dev/sda6

sudo mkdir -p /mnt/new_root
sudo mount /dev/sda5 /mnt/new_root
```

Check the new UUIDs with `lsblk -o NAME,SIZE,FSTYPE,LABEL,UUID /dev/sda`.

### Step 2: Bulk `rsync` + Final Delta

Exclude virtual filesystems, mountpoints, and **any loop-mounted `.ext4` workspace mountpoint** (so the backing `.ext4` image file is copied cleanly without duplicating its mounted view):

```bash
sudo rsync -aAXH --numeric-ids --info=progress2 \
  --exclude="/dev/*" \
  --exclude="/proc/*" \
  --exclude="/sys/*" \
  --exclude="/tmp/*" \
  --exclude="/run/*" \
  --exclude="/mnt/*" \
  --exclude="/media/*" \
  --exclude="/boot/efi/*" \
  --exclude="/lost+found" \
  --exclude="/path/to/loop-mounted-workspace/files/*" \
  / /mnt/new_root/

# Ensure empty mountpoint directories exist
sudo mkdir -p /mnt/new_root/{dev,proc,sys,tmp,run,mnt,media,boot/efi}
sudo chmod 1777 /mnt/new_root/tmp
sudo sync
```

Run the same `rsync` command once more right before updating `fstab`/GRUB to capture any final deltas.

### Step 3: Update `/etc/fstab` & Custom GRUB (`40_custom`)

1. Replace the old root & swap UUIDs in `/mnt/new_root/etc/fstab` with the new `/dev/sda5` and `/dev/sda6` UUIDs (keeping `/boot/efi` and `/mnt/windows-ssd` unchanged).
2. Update `resume=UUID=<NEW_SWAP_UUID>` in `/mnt/new_root/etc/default/grub`.
3. If using ArchMerOS's custom GRUB contract (`/etc/grub.d/10_linux` disabled at mode `0644` and 6 curated entries in `/etc/grub.d/40_custom` with `dracut` `layout=other`), update `/mnt/new_root/etc/grub.d/40_custom` so all 6 entries point to `<NEW_ROOT_UUID>` and `<NEW_SWAP_UUID>` (or run `apply-bootloader-system.sh` inside the new root chroot — never copy a placeholder `40_custom` or re-enable `10_linux`).
4. **Two-stage GRUB cutover (safe fallback):**
   - While EFI `grubx64.efi` still reads `/boot/grub/grub.cfg` from the **old** SSD, add the new SSD entries at the top of the **old** SSD's `/etc/grub.d/40_custom`, keep the old SSD entries below them as fallback, regenerate `/boot/grub/grub.cfg`, and set the new SSD entry as default (`grub-set-default`).
   - Also pre-generate `/mnt/new_root/boot/grub/grub.cfg` via `sudo arch-chroot /mnt/new_root grub-mkconfig -o /boot/grub/grub.cfg`.

### Step 4: Reboot, Verify, and Point EFI to the New SSD

After rebooting into the new partition:

```bash
# Confirm running on the new root & swap
findmnt /
swapon --show

# Mount old root read-only to verify contents (including loop-mounted workspace)
sudo mkdir -p /tmp/old_root /tmp/old_ws
sudo mount -o ro /dev/sdc1 /tmp/old_root
sudo mount -o ro,loop /tmp/old_root/path/to/workspace.ext4 /tmp/old_ws

# Verify loop workspace contents match 100%
sudo rsync -aAXHn --itemize-changes --numeric-ids /tmp/old_ws/ /path/to/loop-mounted-workspace/files/

# Verify no missing system/project files
sudo rsync -aAXHn --itemize-changes --numeric-ids \
  --exclude="/dev/*" --exclude="/proc/*" --exclude="/sys/*" --exclude="/tmp/*" --exclude="/run/*" \
  --exclude="/mnt/*" --exclude="/media/*" --exclude="/boot/efi/*" --exclude="/lost+found" \
  --exclude="/etc/fstab" --exclude="/etc/default/grub" --exclude="/etc/grub.d/*" --exclude="/boot/grub/*" \
  --exclude="/var/log/*" --exclude="/var/cache/*" --exclude="/home/*/.cache/*" \
  /tmp/old_root/ /

sudo umount /tmp/old_ws /tmp/old_root
```

Once verified, install GRUB from the **new** root so `/boot/efi/EFI/<BootID>/grubx64.efi` reads `/dev/sda5/boot/grub/grub.cfg` directly.

> **Critical UEFI NVRAM check:** Verify `test -d /sys/firmware/efi/efivars` **before** running `grub-install`. If `efivars` are available, omit `--no-nvram` so `grub-install` registers the `BootXXXX` NVRAM entry, and verify with `efibootmgr -v` that `ArchMerOS` points to the ESP's `PARTUUID` and `\EFI\ArchMerOS\grubx64.efi` (adjusting `BootOrder` while keeping `Windows Boot Manager`). Only pass `--no-nvram` if `efivars` are absent (BIOS/CSM mode), and remember that switching firmware to **UEFI Only** later requires registering the UEFI NVRAM entry explicitly (see [ArchMerOS UEFI boot recovery runbook](archmeros-uefi-boot-recovery-2026-12-03.md)).

```bash
# In true UEFI mode (test -d /sys/firmware/efi/efivars):
sudo grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=ArchMerOS --recheck
sudo grub-mkconfig -o /boot/grub/grub.cfg
sudo grub-set-default "ArchMerOS"
sudo efibootmgr -v
```

Reboot once more to confirm independent booting from the new SSD before touching the old drive.

---

## 6. Wiping, Discarding & Bad-Block Checking the Old SSD

Only after the independent reboot succeeds:

```bash
# 1. Verify /dev/sdc is completely unmounted
lsblk /dev/sdc

# 2. Wipe old filesystem/partition signatures and discard all flash blocks
sudo wipefs -a /dev/sdc1 /dev/sdc2 /dev/sdc
sudo blkdiscard -v /dev/sdc

# 3. Create a clean GPT + ext4 partition
sudo parted -s /dev/sdc mklabel gpt
sudo parted -s /dev/sdc mkpart primary ext4 1MiB 100%
sudo partprobe /dev/sdc
sudo mkfs.ext4 -F -L SSD240 /dev/sdc1

# 4. Run a read-only bad-blocks scan
sudo badblocks -sv -b 4096 /dev/sdc1
```
