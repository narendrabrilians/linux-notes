# `sed`

**Pengertian**

`sed` adalah stream editor untuk substitusi, filtering, delete line, dan print range dari text stream. Tool ini cocok untuk perubahan text sederhana yang bisa diekspresikan sebagai pattern dan replacement.

`sed` membaca input line by line. Untuk edit file konfigurasi, selalu test output tanpa `-i` sebelum mengubah file langsung.

**Syntax**

```bash
sed [OPTION]... SCRIPT [FILE]...
```

**Opsi/pola penting**

- `s/old/new/`: replace pertama per line.
- `s/old/new/g`: replace semua match per line.
- `-n`: suppress automatic print.
- `-i`: edit file in-place.

**Command umum**

```bash
sed 's/http/https/' config.txt
sed 's/http/https/g' config.txt
sed -n '1,20p' file.txt
sed '/debug/d' app.log
sed -i.bak 's/old/new/g' config.conf
sed -n '/BEGIN/,/END/p' file.txt
```

**Catatan sysadmin/security**

Gunakan backup saat `sed -i`, terutama pada config produksi. Regex `sed` bisa berbeda antar implementasi; test output tanpa `-i` lebih dulu.

**Delimiter alternatif**

Jika pattern berisi `/`, gunakan delimiter lain agar command lebih mudah dibaca:

```bash
sed 's#/old/path#/new/path#g' config.txt
```

**Common mistakes**

- memakai `sed -i` tanpa backup
- tidak escape karakter regex
- mengubah terlalu banyak line karena pattern terlalu luas
- memakai `sed` untuk format structured seperti JSON
