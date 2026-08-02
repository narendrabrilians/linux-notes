# `touch`

**Pengertian**

`touch` membuat file kosong atau mengubah access/modification timestamp file.

**Syntax**

```bash
touch [OPTION]... FILE...
```

**Opsi penting**

- `-c`: jangan membuat file baru jika belum ada.
- `-t`: set timestamp manual.
- `-r FILE`: pakai timestamp dari file referensi.

**Command umum**

```bash
touch app.log
touch file1 file2
touch -c existing.txt
touch -r old.conf new.conf
```

**Catatan sysadmin/security**

Timestamp bisa menjadi bukti investigasi. Jangan memakai `touch` pada file bukti tanpa alasan, karena metadata akan berubah.

