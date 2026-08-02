# `xargs`

**Pengertian**

`xargs` membaca item dari stdin lalu membangun command line untuk menjalankan command lain. Tool ini dipakai saat output satu command perlu menjadi argument command berikutnya. Dalam administrasi Linux, `xargs` sering dipasangkan dengan `find`, `grep`, `chmod`, `rm`, atau command audit massal.

Secara default, `xargs` memisahkan input berdasarkan whitespace. Untuk filename aman, terutama yang mengandung spasi, newline, quote, atau karakter aneh, gunakan null-delimited input.

**Syntax**

```bash
xargs [OPTION]... COMMAND
```

**Opsi penting**

- `-0`: input null-delimited.
- `-r`: jangan jalan jika input kosong pada GNU xargs.
- `-n N`: jumlah argument per command.
- `-P N`: parallel processes.
- `-I {}`: placeholder.
- `-t`: print command sebelum dijalankan.
- `-p`: prompt sebelum menjalankan command.

**Command umum**

```bash
find . -type f -name "*.log" -print0 | xargs -0 grep -n "error"
find . -type f -print0 | xargs -0 -r chmod 640
printf '%s\n' host1 host2 | xargs -n1 ping -c1
```

**Catatan sysadmin/security**

Untuk filename aman, kombinasikan `find -print0` dengan `xargs -0`. Gunakan `-r` pada GNU xargs agar command tidak berjalan saat input kosong.

`xargs -P` bisa mempercepat pekerjaan, tetapi juga bisa membuat load tinggi, membanjiri network, atau memicu rate limit. Untuk command destruktif, gunakan `-t` atau `-p` saat dry-run.

**Common mistakes**

- memproses filename dengan spasi tanpa `-0`
- menjalankan command saat input kosong
- memakai parallelism terlalu tinggi di server produksi
- mengira `xargs` sama dengan pipe biasa; pipe mengirim stdin, `xargs` membangun argument
