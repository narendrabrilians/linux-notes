# `tar`

**Pengertian**

`tar` membuat, membaca, dan mengekstrak archive. Sering dipakai untuk backup, transfer directory, dan packaging sederhana.

**Syntax**

```bash
tar [OPTION...] [FILE]...
```

**Opsi penting**

- `-c`: create archive.
- `-x`: extract archive.
- `-t`: list archive.
- `-f FILE`: nama archive.
- `-z`: gzip compression.
- `-J`: xz compression.
- `-v`: verbose.

**Command umum**

```bash
tar -czf etc-backup.tar.gz /etc
tar -tzf etc-backup.tar.gz
tar -xzf etc-backup.tar.gz
tar -xzf archive.tar.gz -C /restore
```

**Catatan sysadmin/security**

Saat extract archive dari sumber tidak trusted, list dulu dengan `tar -tf` dan extract ke directory sementara. Waspadai path traversal dan overwrite file.

