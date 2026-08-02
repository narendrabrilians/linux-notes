# `du`

**Pengertian**

`du` menghitung disk usage file atau directory.

**Syntax**

```bash
du [OPTION]... [FILE]...
```

**Opsi penting**

- `-h`: human-readable.
- `-s`: summary.
- `-x`: stay on one filesystem.
- `--max-depth=N`: batasi kedalaman.

**Command umum**

```bash
du -sh /var/log
du -h --max-depth=1 /var | sort -h
du -xh / | sort -h
```

**Catatan sysadmin/security**

`du` dan `df` bisa berbeda jika ada deleted file yang masih dibuka process. Cek dengan `lsof +L1`.

