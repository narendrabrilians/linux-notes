# `rm`

**Pengertian**

`rm` menghapus file atau directory tree dengan melepas nama file dari directory entry. Untuk regular file, data fisik belum tentu langsung hilang dari storage; storage baru benar-benar bisa dipakai ulang setelah tidak ada hard link dan tidak ada process yang masih membuka file tersebut. Secara default `rm` tidak menghapus directory, sehingga directory membutuhkan opsi recursive.

`rm` bukan secure erase tool. Pada filesystem modern, SSD, snapshot, backup, copy-on-write filesystem, dan journaling, data yang sudah dihapus masih bisa ada di tempat lain.

**Syntax**

```bash
rm [OPTION]... FILE...
```

**Opsi penting**

- `-r`, `-R`, `--recursive`: hapus directory dan isinya.
- `-f`, `--force`: abaikan file yang tidak ada dan jangan prompt.
- `-i`: prompt sebelum setiap penghapusan.
- `-I`: prompt sekali untuk operasi besar atau recursive.
- `--`: stop option parsing, berguna untuk nama file yang diawali `-`.

**Kapan dipakai**

- cleanup temporary file
- menghapus build artifact
- menghapus log/archive yang sudah melewati retention
- membersihkan directory kerja yang bisa dibuat ulang

**Workflow aman**

```bash
pwd
ls -ld -- target-dir
find target-dir -maxdepth 1 -type f -name "*.tmp" -print
find target-dir -maxdepth 1 -type f -name "*.tmp" -delete
```

Untuk recursive delete, biasakan validasi path secara eksplisit:

```bash
target="/var/tmp/app-cache"
[ -n "$target" ] && [ "$target" != "/" ] && rm -rf -- "$target"
```

**Command umum**

```bash
rm file.txt
rm -- "-weird-name"
rm -i *.log
rm -r old-dir/
rm -rf build/
find . -type f -name "*.tmp" -print
find . -type f -name "*.tmp" -delete
```

**Catatan sysadmin/security**

Gunakan `rm -I` untuk operasi besar agar ada satu prompt konfirmasi. Hindari `rm -rf "$dir/"*` jika variable bisa kosong atau path bisa salah. Untuk file yang namanya diawali dash, gunakan `rm -- -filename` atau `rm ./-filename`.

Jika `df` masih penuh setelah file besar dihapus, kemungkinan file tersebut masih dibuka oleh process. Cek dengan:

```bash
lsof +L1
```

**Common mistakes**

- mengira `rm` bisa dipakai sebagai secure deletion
- memakai wildcard tanpa melihat hasil expansion
- menghapus symlink target karena salah memahami path
- menjalankan `rm -rf` dari directory yang salah
- lupa bahwa snapshot dan backup masih menyimpan data lama
