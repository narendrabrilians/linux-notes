# `strace`

**Pengertian**

`strace` melacak system call dan signal process. Tool ini berguna saat command gagal tanpa log yang jelas, misalnya file tidak ditemukan, permission denied, DNS lookup gagal, library tidak ketemu, atau process hang saat I/O.

`strace` melihat interaksi process dengan kernel, bukan logic aplikasi tingkat tinggi. Output-nya verbose, tetapi sangat kuat untuk menemukan syscall terakhir sebelum error.

**Syntax**

```bash
strace [OPTION]... COMMAND
strace [OPTION]... -p PID
```

**Opsi penting**

- `-p PID`: attach ke process.
- `-f`: follow child process.
- `-e trace=...`: filter syscall.
- `-o FILE`: tulis output ke file.
- `-tt`: timestamp detail.

**Command umum**

```bash
strace ls /missing
strace -f -o trace.log command
sudo strace -p 1234
strace -e trace=openat,statx command
strace -f -tt -o trace.log command
strace -e trace=network command
```

**Catatan sysadmin/security**

`strace` bisa melihat path, argument, environment tertentu, dan kadang data sensitif. Gunakan hanya dengan otorisasi dan hati-hati menyimpan trace log.

**Pattern troubleshooting**

- `ENOENT`: file/path tidak ditemukan.
- `EACCES`: permission denied.
- `ECONNREFUSED`: koneksi ditolak.
- `ETIMEDOUT`: koneksi timeout.
- `openat(...)`: sering menunjukkan file config/library yang dicari.

**Common mistakes**

- attach ke process produksi tanpa memahami overhead
- lupa `-f` saat process membuat child process
- menyimpan trace berisi secret ke lokasi world-readable
- membaca semua syscall padahal bisa filter dengan `-e trace=...`
