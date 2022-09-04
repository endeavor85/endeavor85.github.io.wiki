
load the USB boot firmware on SD card

update firmware

load OS on SD card

boot to SD card

sudo poweroff

in windows use balena to clone SD card to SSD

boot rpi to SD card

once booted, attach USB SSD

USB SDD should be at /dev/sda

resize /dev/sda2 to grow to the partition to use the full SDD (see https://medium.com/100-days-of-linux/how-to-resize-a-linux-root-file-system-af3e5096b4e4)

sudo fdisk /dev/sda

p

(note the starting sector number of `/dev/sda2`, which is `532480` in the example below)

```txt
Device     Boot  Start      End  Sectors  Size Id Type
/dev/sda1         8192   532479   524288  256M  c W95 FAT32 (LBA)
/dev/sda2       532480 31116287 30583808 14.6G 83 Linux
```

d (delete partition)

2 (delete the second partition)

n (create a new partition)

p (primary partition)

2 (partition 2)

532480 (use the same starting sector number noted before)

[Enter] (use all remaining space)

n (don't remove the signature)

p (print the resulting partition table)

w (save changes)

```sh
pi@raspberrypi:~ $ sudo fdisk /dev/sda

Welcome to fdisk (util-linux 2.36.1).
Changes will remain in memory only, until you decide to write them.
Be careful before using the write command.


Command (m for help): p
Disk /dev/sda: 111.79 GiB, 120034123776 bytes, 234441648 sectors
Disk model:  SA400S37120G
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 33553920 bytes
Disklabel type: dos
Disk identifier: 0x309ac54b

Device     Boot  Start      End  Sectors  Size Id Type
/dev/sda1         8192   532479   524288  256M  c W95 FAT32 (LBA)
/dev/sda2       532480 31116287 30583808 14.6G 83 Linux

Command (m for help): d
Partition number (1,2, default 2): 2

Partition 2 has been deleted.

Command (m for help): p
Disk /dev/sda: 111.79 GiB, 120034123776 bytes, 234441648 sectors
Disk model:  SA400S37120G
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 33553920 bytes
Disklabel type: dos
Disk identifier: 0x309ac54b

Device     Boot Start    End Sectors  Size Id Type
/dev/sda1        8192 532479  524288  256M  c W95 FAT32 (LBA)

Command (m for help): n
Partition type
   p   primary (1 primary, 0 extended, 3 free)
   e   extended (container for logical partitions)
Select (default p): p
Partition number (2-4, default 2):
First sector (532480-234441647, default 589815): 532480
Last sector, +/-sectors or +/-size{K,M,G,T,P} (532480-234441647, default 234441647):

Created a new partition 2 of type 'Linux' and of size 111.5 GiB.
Partition #2 contains a ext4 signature.

Do you want to remove the signature? [Y]es/[N]o:
Do you want to remove the signature? [Y]es/[N]o: n

Command (m for help): p

Disk /dev/sda: 111.79 GiB, 120034123776 bytes, 234441648 sectors
Disk model:  SA400S37120G
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 33553920 bytes
Disklabel type: dos
Disk identifier: 0x309ac54b

Device     Boot  Start       End   Sectors   Size Id Type
/dev/sda1         8192    532479    524288   256M  c W95 FAT32 (LBA)
/dev/sda2       532480 234441647 233909168 111.5G 83 Linux

Command (m for help): w
```

```sh
sudo resize2fs /dev/sda2
```

if prompted to run `e2fsck`:

```sh
sudo e2hsck -f /dev/sda2
```

poweroff the pi

remove the SD card

power on

the rpi should now boot to the USB SSD

