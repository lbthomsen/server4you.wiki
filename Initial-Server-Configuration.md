## Prerequisites

1. Freshly purchased Server4You dedicated server.

## Migration to RAID1+LVM

The server comes with two physical disks: ```/dev/sda``` and ```/dev/sdb```.  The second of these are unused at delivery.

1. Unmount 

Unmount ```/dev/sdb1```:

```
# umount /mnt/sdb
```