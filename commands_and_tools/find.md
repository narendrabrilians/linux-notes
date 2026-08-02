# `find`

**Pengertian**

`find` mencari file dalam directory hierarchy dengan mengevaluasi expression dari kiri ke kanan. Expression bisa berupa test, operator, dan action. Tool ini sangat penting untuk cleanup, audit permission, incident response, backup selection, dan mencari file berdasarkan metadata.

Berbeda dari `grep`, `find` fokus pada metadata file dan path. Untuk mencari isi file, kombinasikan `find` dengan `grep`, `rg`, atau tool parser lain.

**Syntax**

```bash
find [STARTING_POINT...] [EXPRESSION]
```

**Opsi dan expression penting**

- `-name`, `-iname`: match nama.
- `-type f|d|l`: file, directory, symlink.
- `-mtime`, `-mmin`: berdasarkan modification time.
- `-size`: berdasarkan ukuran.
- `-user`, `-group`: berdasarkan owner.
- `-perm`: berdasarkan permission.
- `-print0`: output null-delimited.
- `-exec ... {} \;`: jalankan command per match.
- `-exec ... {} +`: jalankan command dengan banyak file per invocation.
- `-maxdepth N`: batasi kedalaman traversal.
- `-xdev`: jangan masuk ke filesystem lain.

**Konsep waktu**

- `-mtime -7`: modified kurang dari 7 hari.
- `-mtime +30`: modified lebih dari 30 hari.
- `-mmin -60`: modified kurang dari 60 menit.
- `-ctime`: metadata change time, bukan creation time.
- `-atime`: access time, bisa dipengaruhi mount option seperti `noatime` atau `relatime`.

**Permission audit**

```bash
find / -xdev -perm -4000 -type f -print
find / -xdev -perm -2000 -type f -print
find /var/www -type f -perm /002 -print
find /home -type f -name "id_rsa" -print
```

Arti:

- `-perm -4000`: file dengan SUID bit.
- `-perm -2000`: file dengan SGID bit.
- `-perm /002`: file yang writable oleh others.

**Command umum**

```bash
find /var/log -type f -name "*.log"
find . -type f -size +100M
find /home -type f -mtime -7
find . -type f -name "*.tmp" -print
find . -type f -name "*.tmp" -delete
find . -type f -print0 | xargs -0 grep -n "secret"
```

**Catatan sysadmin/security**

Test dengan `-print` sebelum `-delete`. `find` dengan `-delete` otomatis memakai traversal depth-first; jangan taruh `-delete` sebelum filter karena expression dievaluasi sesuai urutan.

Untuk path yang mungkin punya whitespace/newline, gunakan `-print0` dan `xargs -0`. Saat mencari dari `/`, pakai `-xdev` agar tidak masuk ke mount lain seperti `/proc`, `/sys`, NFS, atau backup mount.

**Common mistakes**

- memakai `-name *.log` tanpa quote, sehingga shell expand pattern lebih dulu
- lupa membatasi scope sehingga scan masuk ke filesystem network
- menjalankan `-exec rm` sebelum melihat hasil `-print`
- mengira `ctime` berarti creation time
