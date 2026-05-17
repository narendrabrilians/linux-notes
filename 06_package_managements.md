# Package Management

## Ringkasan

Chapter ini membahas konsep package management dan workflow dasar pada distro keluarga Debian dan RHEL.

Cakupan utama:

- package, dependency, dan repository
- perbedaan `apt`, `dnf`, `dpkg`, dan `rpm`
- install, update, upgrade, remove, dan cleanup
- troubleshooting dependency dan repository

## Konsep Dasar

### Apa Itu Package

Package adalah bundel software yang biasanya berisi:

- binary
- library
- file konfigurasi
- metadata
- dependency information

### Apa Itu Dependency

Dependency adalah package lain yang diperlukan agar software dapat berjalan.

Contoh:

- web browser membutuhkan library grafis
- Python application bisa membutuhkan package runtime tertentu
- database client bisa membutuhkan library SSL

Package manager membantu memastikan dependency ini ikut tersedia.

### Package Manager Level Tinggi dan Rendah

Pada banyak distro, ada dua lapisan:

| Lapisan | Contoh | Fungsi |
| --- | --- | --- |
| Level tinggi | `apt`, `dnf` | Menangani repo, dependency, install, update |
| Level rendah | `dpkg`, `rpm` | Menangani package file lokal dan database package |

Contoh hubungan:

- pada Debian dan Ubuntu, `apt` bekerja di atas `dpkg`
- pada RHEL, CentOS, Rocky, AlmaLinux, `dnf` bekerja di atas `rpm`

## Repository

Repository adalah sumber package yang diketahui sistem.

Repository biasanya berisi:

- package metadata
- daftar versi
- dependency information
- file package

Contoh lokasi konfigurasi pada Debian dan Ubuntu:

```text
/etc/apt/sources.list
/etc/apt/sources.list.d/
```

Pada sistem berbasis `dnf`, repo sering dikelola lewat file seperti:

```text
/etc/yum.repos.d/
```

## Perintah apt

### Refresh Metadata

```bash
sudo apt update
```

Ini tidak menginstal package, tetapi memperbarui informasi package yang tersedia.

### Install Package

```bash
sudo apt install nginx
```

### Upgrade Package

```bash
sudo apt upgrade
```

### Full Upgrade

```bash
sudo apt full-upgrade
```

Perbedaannya:

- `upgrade` cenderung lebih konservatif
- `full-upgrade` dapat menambah atau menghapus package jika dibutuhkan untuk menyelesaikan dependency

### Remove Package

```bash
sudo apt remove nginx
```

### Remove Beserta Config Tertentu

```bash
sudo apt purge nginx
```

### Membersihkan Dependency yang Tidak Lagi Dipakai

```bash
sudo apt autoremove
```

### Cari Package

```bash
apt search nginx
apt show nginx
```

## Perintah dnf

### Install Package

```bash
sudo dnf install nginx
```

### Upgrade Package

```bash
sudo dnf upgrade
```

### Remove Package

```bash
sudo dnf remove nginx
```

### Search Package

```bash
dnf search nginx
dnf info nginx
```

### List Version Tersedia

```bash
dnf list nginx --showduplicates
```

## dpkg dan rpm

### `dpkg`

Untuk package lokal `.deb`:

```bash
sudo dpkg -i package.deb
```

Jika dependency belum lengkap:

```bash
sudo apt -f install
```

### `rpm`

Untuk package lokal `.rpm`:

```bash
sudo rpm -ivh package.rpm
```

Namun dalam praktik modern, install package lokal sering lebih aman melalui `dnf` karena dependency bisa dikelola lebih baik.

## Update vs Upgrade

Ini salah satu kebingungan paling umum.

### Pada apt

```bash
sudo apt update
```

Artinya:

- memperbarui metadata package
- belum menginstal update software

```bash
sudo apt upgrade
```

Artinya:

- meng-upgrade package terpasang berdasarkan metadata terbaru

## Third-Party Repository

Kadang admin perlu menambahkan repository tambahan.

Contoh pada Ubuntu:

```bash
sudo add-apt-repository ppa:ondrej/php
sudo apt update
```

Namun third-party repo harus ditambahkan dengan hati-hati karena:

- bisa membawa dependency berbeda
- bisa menggantikan package resmi
- bisa memengaruhi stabilitas sistem

## Security dan Package Management

Package management sangat penting untuk security karena banyak patch keamanan didistribusikan lewat repository resmi.

Prinsip penting:

- update keamanan sebaiknya tidak diabaikan
- jangan asal percaya repository pihak ketiga
- verifikasi sumber package
- pisahkan kebutuhan lab, development, dan production

## Konsep Package State

Hal yang sering perlu dipahami:

- package terinstal
- package tersedia di repo
- package dihapus
- package config bisa masih tertinggal
- dependency bisa jadi auto-installed

Pada Debian dan Ubuntu, package yang diinstal otomatis sebagai dependency bisa dihapus oleh `autoremove` jika tidak lagi dibutuhkan.

## Package Hold

Kadang admin ingin menahan package agar tidak di-upgrade.

Contoh pada Debian dan Ubuntu:

```bash
sudo apt-mark hold nginx
sudo apt-mark unhold nginx
```

Ini berguna jika:

- ada issue kompatibilitas
- upgrade tertentu ingin ditunda

## Verifikasi dan Integritas

Terkadang kita perlu memastikan package atau file dari package tidak rusak.

Contoh tool pada Debian dan Ubuntu:

```bash
debsums
```

Ini membantu untuk:

- troubleshooting file corruption
- audit perubahan file package tertentu

## Snap dan Paket Universal

Pada sebagian distro, selain package manager tradisional ada juga paket universal seperti:

- `snap`
- `flatpak`

Contoh:

```bash
sudo snap install code --classic
```

Keuntungan umum:

- distribusi software lebih mudah lintas distro
- dependency lebih terisolasi

Konsekuensi umum:

- footprint bisa lebih besar
- integrasi sistem bisa berbeda
- workflow update dan config tidak selalu sama dengan package native distro

## Common Troubleshooting

### Install Gagal Karena Dependency

Pada Debian dan Ubuntu:

```bash
sudo apt -f install
```

Pada RHEL family, cek pesan `dnf` dengan teliti karena biasanya dependency conflict dijelaskan cukup jelas.

### Repository Error

Curigai:

- network problem
- DNS problem
- mirror bermasalah
- repo file salah
- GPG key belum benar

### Upgrade Menyebabkan Masalah

Pertanyaan penting:

- package mana yang berubah?
- ada repo pihak ketiga?
- ada config lokal yang bentrok?
- apakah ini production system?

### Disk Penuh Saat Update

Cek:

```bash
df -h
du -sh /var/cache
du -sh /var/log
```

Cache package dan log kadang jadi sumber disk usage besar.

## Best Practices

- gunakan repository resmi bila memungkinkan
- jalankan `update` sebelum `install` atau `upgrade`
- baca daftar package yang akan berubah
- hati-hati dengan third-party repo
- gunakan hold jika memang ada alasan kuat
- lakukan backup atau snapshot sebelum upgrade besar

## Common Mistakes

- mengira `apt update` sama dengan `apt upgrade`
- menambah terlalu banyak repository pihak ketiga
- mengabaikan dependency conflict
- upgrade sistem produksi tanpa verifikasi perubahan
- menghapus package tanpa memahami dampak ke dependency lain

## Command Penting

```bash
sudo apt update
sudo apt install nginx
sudo apt upgrade
sudo apt full-upgrade
sudo apt remove nginx
sudo apt purge nginx
sudo apt autoremove
sudo dpkg -i file.deb
sudo dnf install nginx
sudo dnf upgrade
sudo dnf remove nginx
```

## Ringkasan Command

```bash
sudo apt update
sudo apt install nginx
sudo apt upgrade
sudo apt full-upgrade
sudo apt remove nginx
sudo apt purge nginx
sudo apt autoremove
sudo dpkg -i file.deb
sudo dnf install nginx
sudo dnf upgrade
sudo dnf remove nginx
```
