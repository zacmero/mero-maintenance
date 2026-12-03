# HDD recovery notes

## Drive and symptoms

- Drive: `/dev/sdb`, previously identified as WDC WD20EZRX-00D8PB0, approximately 2 TB.
- Partition: `/dev/sdb2`, NTFS, approximately 953 GB; volume ID `A65602225601F439`.
- Mount point: `/run/media/zacmero/A65602225601F439`.
- The default kernel `ntfs3` driver allowed read-only mounting but refused writable mounting with a generic filesystem/superblock error.
- Kernel messages observed on 2026-11-03: `It is recommended to use chkdsk.` and `Volume contains 1 bad blocks in 1 fragments.` This is a filesystem-reported bad-block entry; physical drive health has not been established with SMART diagnostics.

## Working access methods

Read-only access worked:

```bash
rtk proxy udisksctl mount -b /dev/sdb2 -o ro
```

For writable access, unmount first, then explicitly request filesystem type `ntfs`. This selected the alternate userspace NTFS driver (`fuseblk`) and successfully mounted writable:

```bash
rtk proxy udisksctl unmount -b /dev/sdb2
rtk proxy udisksctl mount -b /dev/sdb2 -t ntfs -o rw
```

Requesting `-t ntfs-3g` directly was rejected by UDisks as an unsupported filesystem type. `-t ntfs` worked. No forced mount, ntfsfix, or chkdsk was used. Successful writable access is a workaround, not evidence that the filesystem or drive is repaired.

## Digital Marketing recovery — 2026-11-03

- Original: `/run/media/zacmero/A65602225601F439/1-Projects/Digital Marketing`.
- Preserved copy: `/run/media/zacmero/F63685BF368580FB/1. Projects/Digital Marketing` on `/dev/sdd2`.
- Size: 10,949,206,641 bytes (10.95 GB / 10.20 GiB), 1,894 files.
- Copied with `rsync -rlt`; copy completed with exit status 0.
- Verified with `rsync -rcln --itemize-changes` comparing source and destination contents; exit status 0 and no differences reported.
- Destination filesystem flushed with `sync -f` after verification.
- Immediately before deletion, both folders again had matching file counts and total byte sizes.
- At the user's explicit request, deleted only the original Digital Marketing folder using `shutil.rmtree` after verification. Confirmed original absent and destination folder present.
- Source partition cleanly unmounted after deletion. Destination copy remains available.

## Further diagnosis and repair

Recover remaining important data before attempting filesystem repair. Read-only mounting is the preferred access mode for recovery. The alternate writable driver permits changes but does not resolve the underlying warning.

Physical health and the reason for the recorded bad-block entry remain unverified. A SMART report and kernel I/O-error review are the next diagnostic steps. If the drive develops read errors or unstable access, preserve an image to a separate healthy drive before further recovery or repair.

The kernel recommends Windows `chkdsk`; any repair should be performed only after important data is backed up. No filesystem repair or physical-health assessment has been performed in this session.
