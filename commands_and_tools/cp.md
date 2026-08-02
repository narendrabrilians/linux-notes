# `cp`

**Pengertian**

`cp` menyalin file atau directory.

**Syntax**

```bash
cp [OPTION]... SOURCE DEST
cp [OPTION]... SOURCE... DIRECTORY
```

**Opsi penting**

- `-r`, `-R`: copy directory secara recursive.
- `-a`: archive mode, menjaga metadata penting.
- `-p`: preserve mode, ownership, timestamp jika memungkinkan.
- `-i`: prompt sebelum overwrite.
- `-v`: verbose.

**Command umum**

```bash
cp config.conf config.conf.bak
cp -a /etc/nginx /backup/nginx
cp -i *.conf backup/
```

**Catatan sysadmin/security**

Gunakan `cp -a` untuk backup konfigurasi agar permission dan timestamp tidak hilang. Untuk sinkronisasi besar atau incremental, biasanya `rsync` lebih tepat.

