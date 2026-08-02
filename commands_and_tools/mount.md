# `mount`

**Pengertian**

`mount` menempelkan filesystem ke directory tree Linux. Setelah mounted, isi filesystem bisa diakses melalui mount point. Source bisa berupa block device, UUID, LABEL, network filesystem, bind mount, atau pseudo filesystem.

Mount bersifat runtime kecuali didefinisikan di `/etc/fstab` atau dikelola oleh systemd/manager lain.

**Syntax**

```bash
mount [OPTION]... DEVICE DIRECTORY
```

**Opsi penting**

- `-t TYPE`: filesystem type.
- `-o OPTIONS`: mount options.
- `-a`: mount semua entry di `/etc/fstab`.
- `--bind`: bind mount directory.
- `-o ro`: mount read-only.
- `-o noexec,nosuid,nodev`: batasi eksekusi, SUID, dan device file.

**Command umum**

```bash
sudo mount /dev/sdb1 /mnt/data
sudo mount -t xfs /dev/sdb1 /mnt/data
sudo mount -o ro /dev/sdb1 /mnt/recovery
sudo mount -a
sudo mount --bind /srv/data /mnt/data
```

**Catatan sysadmin/security**

Untuk recovery, mount read-only dulu jika integritas data penting. Setelah edit `/etc/fstab`, test dengan `mount -a` sebelum reboot.

Mount option yang sering dipakai untuk hardening:

- `nodev`: device file tidak diperlakukan sebagai device.
- `nosuid`: SUID/SGID bit tidak berlaku.
- `noexec`: binary tidak bisa dieksekusi langsung dari filesystem tersebut.
- `ro`: read-only.

Contoh untuk temporary/user-writable mount:

```bash
sudo mount -o remount,nodev,nosuid,noexec /tmp
```

**Common mistakes**

- mount ke directory yang tidak kosong lalu mengira data lama hilang
- edit `/etc/fstab` tanpa test `mount -a`
- memakai device name tidak stabil seperti `/dev/sdb1` daripada UUID
- lupa bahwa mount manual hilang setelah reboot
