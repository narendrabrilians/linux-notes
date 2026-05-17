# Users, Groups, and Permissions

## Ringkasan

Chapter ini membahas manajemen user, group, `sudo`, ownership, permission, dan special permission bits pada Linux.

Cakupan utama:

- jenis user
- file sistem identitas
- pembuatan dan pengelolaan user
- group dan membership
- `sudo`
- permission simbolik dan numerik
- special bits: SUID, SGID, dan sticky bit

## Konsep

Linux membedakan akses berdasarkan:

- identity
- group membership
- ownership
- permission

Komponen ini dipakai untuk:

- login dan autentikasi
- pembatasan akses file
- eksekusi command administratif
- isolasi antar user dan service

## Jenis User

### Root

`root` adalah user administratif dengan `UID 0`.

Karakteristik:

- akses tertinggi pada sistem
- dapat mengubah konfigurasi, file, user, dan service
- tetap bisa dibatasi oleh mekanisme seperti `SELinux`

### Regular User

Regular user dipakai untuk aktivitas sehari-hari.

Karakteristik:

- hak akses terbatas
- tidak dapat mengubah sistem secara bebas
- lebih aman untuk penggunaan harian

### Service User

Service user dipakai untuk menjalankan daemon atau aplikasi tertentu.

Contoh:

- `www-data`
- `nginx`
- `mysql`
- `postgres`

Tujuan:

- membatasi dampak jika service mengalami compromise
- menghindari service berjalan sebagai `root`

## File Identitas Sistem

### `/etc/passwd`

Berisi informasi dasar user:

- username
- UID
- GID
- home directory
- login shell

Contoh:

```bash
cat /etc/passwd
getent passwd
getent passwd root
```

### `/etc/shadow`

Berisi:

- password hash
- password aging
- informasi expiry

Contoh:

```bash
sudo cat /etc/shadow
```

### `/etc/group`

Berisi:

- group name
- GID
- member group

Contoh:

```bash
cat /etc/group
getent group
```

## Informasi User dan Group

### Melihat Identitas User Saat Ini

```bash
id
whoami
groups
```

### Melihat User Tertentu

```bash
id username
groups username
getent passwd username
```

## Membuat dan Mengelola User

### Membuat User

```bash
sudo useradd username
sudo useradd -m username
sudo useradd -m -s /bin/bash username
sudo useradd -m -G wheel username
```

Opsi umum:

- `-m` buat home directory
- `-s` tentukan shell
- `-G` tambahkan secondary group
- nama group administratif sering `wheel` pada RHEL, Fedora, dan turunannya
- pada Debian atau Ubuntu, group yang umum adalah `sudo`

### Mengatur Password

```bash
sudo passwd username
```

### Mengubah User

```bash
sudo usermod -s /bin/bash username
sudo usermod -d /home/newhome -m username
sudo usermod -aG wheel username
```

Catatan:

- gunakan `-aG` saat menambah secondary group
- `-G` tanpa `-a` dapat mengganti daftar group tambahan yang sudah ada
- sesuaikan nama group administratif dengan distro, misalnya `wheel` atau `sudo`

### Menghapus User

```bash
sudo userdel username
sudo userdel -r username
```

`-r` juga menghapus home directory user.

## Password Policy

### Status Password

```bash
passwd -S username
chage -l username
```

### Mengatur Password Aging

```bash
sudo chage -M 90 username
sudo chage -m 7 username
sudo chage -W 14 username
```

Contoh arti opsi:

- `-M` maksimum umur password
- `-m` minimum umur password
- `-W` warning sebelum expiry

## Group Management

### Membuat Group

```bash
sudo groupadd developers
sudo groupadd -g 1005 developers
```

### Mengubah Group

```bash
sudo groupmod -n newgroup oldgroup
sudo groupmod -g 1050 developers
```

### Menghapus Group

```bash
sudo groupdel developers
```

### Menambah User ke Group

```bash
sudo usermod -aG developers username
```

### Melihat Group User

```bash
groups username
id username
```

## `su` dan `sudo`

### `su`

`su` berpindah menjadi user lain.

```bash
su - username
su -
```

Catatan:

- `su -` memuat login shell target
- biasanya meminta password user target

### `sudo`

`sudo` menjalankan command sebagai user lain, default-nya `root`.

```bash
sudo apt update
sudo systemctl restart nama-service
sudo -u www-data id
```

Keuntungan `sudo`:

- audit trail lebih jelas
- tidak perlu login langsung sebagai `root`
- hak akses bisa dibatasi per user atau group

### Melihat Hak `sudo`

```bash
sudo -l
```

### File Konfigurasi `sudo`

File utama:

```text
/etc/sudoers
```

Edit dengan:

```bash
sudo visudo
```

Verifikasi:

```bash
sudo visudo -c
```

### Contoh Aturan `sudo`

```text
username ALL=(ALL:ALL) ALL
%sudo ALL=(ALL:ALL) ALL
```

Contoh `NOPASSWD`:

```text
username ALL=(ALL:ALL) NOPASSWD: /usr/bin/systemctl restart nginx
```

Gunakan `NOPASSWD` secara hati-hati.

## Ownership

Setiap file atau direktori memiliki:

- owner user
- owner group

Lihat ownership:

```bash
ls -l file.txt
stat file.txt
```

Ubah owner:

```bash
sudo chown username file.txt
sudo chown username:groupname file.txt
sudo chown -R username:groupname directory/
```

Ubah group:

```bash
sudo chgrp groupname file.txt
sudo chgrp -R groupname directory/
```

## Permission Dasar

Permission dasar:

- `r` read
- `w` write
- `x` execute

Permission dibagi untuk:

- user
- group
- others

Contoh:

```text
-rwxr-xr--
```

Arti:

- owner: `rwx`
- group: `r-x`
- others: `r--`

### Permission pada File

- `r`: baca isi file
- `w`: ubah isi file
- `x`: eksekusi file

### Permission pada Direktori

- `r`: lihat nama entry
- `w`: buat, hapus, rename entry
- `x`: masuk atau traverse direktori

## Mengubah Permission

### Mode Simbolik

```bash
chmod u+x script.sh
chmod g-w file.txt
chmod o+r file.txt
chmod -R u+rwX directory/
```

### Mode Numerik

Nilai umum:

- `4` read
- `2` write
- `1` execute

Contoh:

```bash
chmod 755 script.sh
chmod 644 file.txt
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

Arti umum:

- `755`: owner `rwx`, group `r-x`, others `r-x`
- `644`: owner `rw-`, group `r--`, others `r--`

## `umask`

`umask` menentukan permission default saat file atau direktori dibuat.

Lihat nilai saat ini:

```bash
umask
umask -S
```

Contoh umum:

- file dasar sering mulai dari `666`
- direktori dasar sering mulai dari `777`
- kemudian dikurangi oleh `umask`

## Special Permission Bits

### SUID

SUID membuat executable berjalan dengan effective user ID milik owner file.

Contoh:

```bash
ls -l /usr/bin/passwd
```

Sering terlihat sebagai:

```text
-rwsr-xr-x
```

Set dengan:

```bash
chmod u+s file
chmod 4755 file
```

### SGID

SGID pada file executable membuat process berjalan dengan group file.

SGID pada direktori membuat file baru mewarisi group direktori.

Set dengan:

```bash
chmod g+s dir
chmod 2775 dir
```

### Sticky Bit

Sticky bit pada direktori mencegah user menghapus file milik user lain walaupun direktori writable.

Contoh klasik:

```bash
ls -ld /tmp
```

Biasanya:

```text
drwxrwxrwt
```

Set dengan:

```bash
chmod +t dir
chmod 1777 dir
```

## Permission yang Sering Dipakai

| Object | Permission umum |
| --- | --- |
| Script executable | `755` |
| File teks biasa | `644` |
| Private key SSH | `600` |
| Direktori `.ssh` | `700` |
| Shared directory SGID | `2775` |
| `/tmp` style directory | `1777` |

## Troubleshooting

### User Tidak Bisa Menulis File

Cek:

```bash
ls -l file.txt
id username
namei -l /path/to/file.txt
```

Curigai:

- owner salah
- group salah
- directory parent tidak bisa diakses

### `sudo` Gagal

Cek:

```bash
sudo -l
visudo -c
id username
```

Curigai:

- user tidak ada di group yang benar
- aturan `sudoers` salah
- syntax `sudoers` rusak

### SSH Key Login Gagal Karena Permission

Cek:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
ls -ld ~/.ssh
ls -l ~/.ssh/authorized_keys
```

## Common Mistakes

- memakai `-G` tanpa `-a` pada `usermod`
- mengedit `/etc/sudoers` tanpa `visudo`
- mengatur permission terlalu longgar seperti `777`
- menganggap permission file sama dengan permission direktori
- memberi `NOPASSWD` terlalu luas

## Command

```bash
id
whoami
groups
getent passwd
getent group
sudo useradd -m -s /bin/bash username
sudo passwd username
sudo usermod -aG wheel username
sudo userdel -r username
sudo groupadd developers
sudo groupdel developers
sudo visudo
sudo -l
ls -l
stat file.txt
sudo chown username:groupname file.txt
chmod 755 script.sh
chmod 600 ~/.ssh/authorized_keys
umask
chage -l username
```
