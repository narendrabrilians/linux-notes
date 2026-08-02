# `rsync`

**Pengertian**

`rsync` menyalin dan menyinkronkan file secara efisien lokal atau remote. Ia membandingkan source dan destination lalu mengirim perubahan yang diperlukan, sehingga cocok untuk backup, deploy artifact, migrasi data, dan sinkronisasi directory besar.

`rsync` bukan hanya `cp` lewat network. Perilaku trailing slash, opsi archive, delete, ownership, permission, dan exclude sangat menentukan hasil akhir.

**Syntax**

```bash
rsync [OPTION]... SRC DEST
```

**Opsi penting**

- `-a`: archive mode.
- `-v`: verbose.
- `-z`: compress transfer.
- `--delete`: hapus file di destination yang tidak ada di source.
- `--dry-run`: simulasi tanpa perubahan.
- `-e ssh`: gunakan SSH sebagai transport.
- `--exclude PATTERN`: exclude path tertentu.
- `--bwlimit=RATE`: batasi bandwidth.
- `--numeric-ids`: preserve UID/GID numerik.

**Command umum**

```bash
rsync -av /etc/ /backup/etc/
rsync -avz app/ user@server:/opt/app/
rsync -av --dry-run --delete src/ dst/
rsync -av --exclude ".git/" src/ dst/
rsync -av --bwlimit=5000 backup/ user@server:/backup/
```

**Catatan sysadmin/security**

Trailing slash penting: `src/` berarti isi directory, `src` berarti directory sebagai item.

```bash
rsync -av src/ dst/
rsync -av src dst/
```

Command pertama menyalin isi `src` ke `dst`. Command kedua membuat atau menyinkronkan `dst/src`.

Selalu gunakan `--dry-run` sebelum `--delete`, terutama pada backup dan production deploy. Untuk transfer via SSH, harden akses remote dengan dedicated user, restricted path, key-based auth, dan logging.

**Common mistakes**

- salah trailing slash
- memakai `--delete` pada destination yang salah
- lupa preserve ownership/permission saat backup
- sinkronisasi dari host yang sudah compromised tanpa verifikasi
