# `umount`

**Pengertian**

`umount` melepas filesystem dari mount point. Setelah unmounted, data pada filesystem tersebut tidak lagi terlihat melalui mount point. Jika ada process yang masih memakai file atau current directory di mount tersebut, `umount` biasanya gagal dengan status busy.

**Syntax**

```bash
umount [OPTION]... TARGET
```

**Opsi penting**

- `-l`: lazy unmount.
- `-f`: force unmount, terutama untuk beberapa network filesystem.
- `-v`: verbose.

**Command umum**

```bash
sudo umount /mnt/data
sudo umount /dev/sdb1
lsof +D /mnt/data
fuser -vm /mnt/data
```

**Catatan sysadmin/security**

Jika busy, cari process yang masih memakai mount point dengan `lsof` atau `fuser`. Current working directory shell juga bisa membuat mount busy.

Workflow aman:

```bash
findmnt /mnt/data
lsof +D /mnt/data
sudo umount /mnt/data
findmnt /mnt/data
```

Hindari `umount -l` tanpa memahami efeknya. Lazy unmount melepas mount dari namespace sekarang, tetapi cleanup sebenarnya terjadi setelah tidak ada reference aktif.

**Common mistakes**

- unmount saat backup/write masih berjalan
- memakai force unmount pada filesystem lokal tanpa alasan kuat
- lupa cek mount child di bawah mount point
- mengira data hilang karena mount dilepas, padahal hanya tidak terlihat dari mount point
