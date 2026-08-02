# `lsblk`

**Pengertian**

`lsblk` menampilkan block device dalam bentuk tree, termasuk disk, partition, LVM, dan mount point.

**Syntax**

```bash
lsblk [OPTION]...
```

**Opsi penting**

- `-f`: tampilkan filesystem, UUID, label.
- `-o`: pilih kolom.
- `-p`: tampilkan full device path.
- `-J`: JSON output.

**Command umum**

```bash
lsblk
lsblk -f
lsblk -o NAME,SIZE,FSTYPE,UUID,MOUNTPOINTS
lsblk -J
```

**Catatan sysadmin/security**

Sebelum operasi storage destruktif, cocokkan device name, size, serial, dan mount point. Device name seperti `/dev/sdb` bisa berubah antar boot.

