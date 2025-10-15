# User Management

## System Accounts

System accounts digunakan oleh sistem operasi dan service internal.

### Ciri-ciri:

- Biasanya dibuat secara otomatis saat instalasi sistem atau software

- Tidak memiliki home directory

- Contoh akun sistem:

  - `daemon`

  - `bin`

  - `sys`

  - `www-data` (untuk web server seperti Apache/Nginx)

  - `nobody`

## Regular Users

Regular users adalah akun yang digunakan oleh user biasa untuk bekerja sehari-hari.

### Ciri-ciri:

- Memiliki **home directory** di `/home/username`

- Dapat membuat dan mengelola file sendiri

- Tidak memiliki akses ke file milik user lain (tanpa izin)

- Tidak bisa menjalankan tugas administratif (kecuali menggunakan `sudo`)

## Superuser (root)

Superuser, atau `root`, adalah akun administrator tertinggi dalam sistem Unix/Linux.

### Ciri-ciri:

- Memiliki **akses penuh** ke seluruh sistem

- Bisa menambah/menghapus user

- Dapat menginstall atau menghapus software

- Bisa mengubah konfigurasi sistem dan mengakses semua file, termasuk milik user lain

- Direktori home biasanya di `/root`