# `gzip`

**Pengertian**

`gzip` melakukan compression file tunggal menggunakan format gzip. Berbeda dengan `tar`, `gzip` bukan archive multi-file.

**Syntax**

```bash
gzip [OPTION]... FILE...
```

**Opsi penting**

- `-d`: decompress.
- `-k`: keep original file.
- `-c`: tulis ke stdout.
- `-1` sampai `-9`: level compression.

**Command umum**

```bash
gzip app.log
gzip -k app.log
gzip -d app.log.gz
gzip -c app.log > app.log.gz
```

**Catatan sysadmin/security**

Untuk banyak file/directory, gunakan `tar -czf`. Untuk log rotation, biasanya `logrotate` yang mengatur compression.

