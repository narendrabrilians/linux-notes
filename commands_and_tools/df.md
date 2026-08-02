# `df`

**Pengertian**

`df` menampilkan penggunaan filesystem: total size, used, available, dan mount point.

**Syntax**

```bash
df [OPTION]... [FILE]...
```

**Opsi penting**

- `-h`: human-readable.
- `-T`: tampilkan filesystem type.
- `-i`: inode usage.
- `-x TYPE`: exclude filesystem type.

**Command umum**

```bash
df -h
df -h /
df -ih
df -hT
```

**Catatan sysadmin/security**

Disk bisa gagal write walau space masih ada jika inode penuh. Cek `df -i` saat banyak file kecil.

