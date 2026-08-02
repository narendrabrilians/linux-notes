# `ls`

**Pengertian**

`ls` menampilkan isi directory atau metadata path tertentu.

**Syntax**

```bash
ls [OPTION]... [FILE]...
```

**Opsi penting**

- `-l`: long listing.
- `-a`: tampilkan hidden file.
- `-h`: human-readable size.
- `-t`: sort by modification time.
- `-r`: reverse order.
- `-d`: tampilkan directory itu sendiri, bukan isinya.

**Command umum**

```bash
ls
ls -al
ls -lh /var/log
ls -ltr
ls -ld /tmp
```

**Catatan sysadmin/security**

Untuk permission investigation, `ls -l` cukup untuk UNIX permission, tetapi pada SELinux gunakan `ls -Z`.

