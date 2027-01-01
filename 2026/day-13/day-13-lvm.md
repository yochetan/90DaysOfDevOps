# Linux Volume Management (LVM)

Environment: Ubuntu 24.04 on AWS EC2, with an extra 10G EBS disk attached as `/dev/nvme1n1`
Goal: create, format, mount and extend a logical volume with LVM.

Switched to root first with `sudo -i`.

## The idea
```
disk  ->  Physical Volume (PV)  ->  Volume Group (VG)  ->  Logical Volume (LV)  ->  filesystem  ->  mount point
```
A plain partition is fixed in size. With LVM, disks are pooled into a volume group, and logical volumes are carved out of it and can be resized later.

## Task 1: Check current storage

```
lsblk
```
```
NAME         MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
nvme0n1      259:0    0    8G  0 disk
├─nvme0n1p1  259:1    0    7G  0 part /
├─nvme0n1p14 259:2    0    4M  0 part
├─nvme0n1p15 259:3    0  106M  0 part /boot/efi
└─nvme0n1p16 259:4    0  913M  0 part /boot
nvme1n1      259:5    0   10G  0 disk
(loop devices for snaps trimmed)
```
```
pvs
vgs
lvs
```
No output from any of the three: there are no LVM objects yet.

```
df -h
```
```
Filesystem       Size  Used Avail Use% Mounted on
/dev/root        6.8G  2.5G  4.3G  37% /
/dev/nvme0n1p16  881M  162M  657M  20% /boot
/dev/nvme0n1p15  105M  6.2M   99M   6% /boot/efi
(tmpfs lines trimmed)
```
- `nvme0n1` is the boot disk (8G). `nvme1n1` (10G) is the new disk with no partitions or mount point, so it is free for LVM.

📸 `screenshots-lvm/01-lsblk-and-mkfs-on-raw-disk.png`

## Task 2: Create the physical volume

```
pvcreate /dev/nvme1n1
pvs
```
```
WARNING: ext4 signature detected on /dev/nvme1n1 at offset 1080. Wipe it? [y/n]: y
  Wiping ext4 signature on /dev/nvme1n1.
  Physical volume "/dev/nvme1n1" successfully created.

  PV           VG Fmt  Attr PSize  PFree
  /dev/nvme1n1    lvm2 ---  10.00g 10.00g
```
- The VG column is empty because the PV isn't in a volume group yet.

## Task 3: Create the volume group

```
vgcreate devops-vg /dev/nvme1n1
vgs
```
```
  Volume group "devops-vg" successfully created
  VG        #PV #LV #SN Attr   VSize   VFree
  devops-vg   1   0   0 wz--n- <10.00g <10.00g
```
- The `<` means slightly under 10 GiB, because LVM keeps a little space for its own metadata.

## Task 4: Create the logical volume

```
lvcreate -L 500M -n app-data devops-vg
lvs
```
```
  Logical volume "app-data" created.
  LV       VG        Attr       LSize
  app-data devops-vg -wi-a----- 500.00m
```

📸 `screenshots-lvm/02-pv-vg-lv-creation.png`

## Task 5: Format and mount

```
mkfs.ext4 /dev/devops-vg/app-data
mkdir -p /mnt/app-data
mount /dev/devops-vg/app-data /mnt/app-data
df -h /mnt/app-data
```
```
mke2fs 1.47.0 (5-Feb-2023)
Creating filesystem with 128000 4k blocks and 128000 inodes
Creating journal (4096 blocks): done
Writing superblocks and filesystem accounting information: done

Filesystem                        Size  Used Avail Use% Mounted on
/dev/mapper/devops--vg-app--data  452M   24K  417M   1% /mnt/app-data
```
- The volume is 500M but `df` shows 452M, because ext4 reserves space for its journal and metadata.
- The device shows up as `/dev/mapper/devops--vg-app--data`. The double dash is how LVM writes the `-` in `devops-vg`.

📸 `screenshots-lvm/03-format-and-mount.png`

## Task 6: Extend the volume

```
lvextend -L +200M /dev/devops-vg/app-data
resize2fs /dev/devops-vg/app-data
df -h /mnt/app-data
```
```
  Size of logical volume devops-vg/app-data changed from 500.00 MiB (125 extents) to 700.00 MiB (175 extents).
  Logical volume devops-vg/app-data successfully resized.

resize2fs 1.47.0 (5-Feb-2023)
Filesystem at /dev/devops-vg/app-data is mounted on /mnt/app-data; on-line resizing required
The filesystem on /dev/devops-vg/app-data is now 179200 (4k) blocks long.

Filesystem                        Size  Used Avail Use% Mounted on
/dev/mapper/devops--vg-app--data  637M   24K  594M   1% /mnt/app-data
```
- Two steps are needed: `lvextend` grows the logical volume, then `resize2fs` grows the filesystem inside it.
- It was done online: the volume stayed mounted the whole time. `df` went from 452M to 637M.

📸 `screenshots-lvm/04-extend-volume.png`

## Challenges Faced
- I ran `mkfs -t ext4 /dev/nvme1n1` on the raw disk before creating the physical volume. When I ran `pvcreate`, it detected the ext4 signature and asked `Wipe it? [y/n]`. The disk was empty, so I answered `y`. On a disk with real data that prompt is a warning to stop and check.
- At first I wasn't sure what to expect from `pvs`, `vgs` and `lvs` on a fresh disk. Empty output simply means no LVM objects exist yet.

## What I Learned
- LVM has layers: disk, physical volume, volume group, logical volume, filesystem. Each has its own commands (`pv*`, `vg*`, `lv*`).
- `lvextend` only grows the volume. The filesystem needs `resize2fs` (or `lvextend -r`) before the extra space shows in `df`.
- A volume can grow while it is mounted, so no downtime is needed.
- The filesystem shows less than the volume size because of ext4 overhead (452M on a 500M volume).
- `pvcreate` warns before wiping an existing filesystem, so read the prompt before typing `y`.

## Not done yet
- This mount does not survive a reboot. To make it permanent I'd add a line to `/etc/fstab` (and test with `mount -a`).

## Why This Matters for DevOps
- **Disks fill up.** With LVM, I can add space to a volume without rebuilding the server.
- **Flexible storage:** several disks can be pooled, and volumes resized later.
- **Incident response:** "disk full" is a common alert, and extending a logical volume is a fast fix.
