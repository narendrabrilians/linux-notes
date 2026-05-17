# Firewalls

## Ringkasan

Chapter ini membahas firewall host Linux dengan fokus pada `firewalld`.

Cakupan utama:

- konsep firewall host
- `firewalld`, zone, service, port, runtime, dan permanent config
- konteks `iptables` dan `nftables`
- troubleshooting rule dan konektivitas

## Konsep

Firewall host memfilter traffic berdasarkan aturan yang diterapkan pada sistem lokal.

Use case umum:

- membatasi port yang terbuka
- membatasi service yang terekspos
- mengurangi attack surface
- mengontrol traffic masuk atau keluar

## `firewalld`

`firewalld` adalah firewall management service yang umum pada distro keluarga Red Hat dan juga tersedia di distro lain.

Keuntungan:

- rule lebih mudah dikelola dibanding penulisan `iptables` manual
- mendukung perubahan runtime
- mendukung zone
- berada di atas backend firewall modern

## `iptables` dan `nftables`

### `iptables`

`iptables` adalah interface firewall klasik Linux.

Masih penting untuk dipahami karena:

- banyak tutorial lama memakainya
- masih muncul di environment tertentu

### `nftables`

`nftables` adalah framework firewall yang lebih modern.

Pada banyak sistem modern, `firewalld` memakai `nftables` sebagai backend.

## Status Service

### Verifikasi

```bash
systemctl status firewalld
firewall-cmd --state
```

### Install pada Ubuntu

```bash
sudo apt update
sudo apt install firewalld
sudo systemctl enable --now firewalld
```

Catatan:

Jika sistem memakai `ufw`, hindari menjalankan dua firewall manager aktif sekaligus tanpa perencanaan.

## Runtime dan Permanent Config

`firewalld` membedakan:

- runtime config
- permanent config

### Runtime

Perubahan berlaku langsung, tetapi tidak selalu bertahan setelah reload atau reboot.

### Permanent

Perubahan disimpan ke konfigurasi permanen.

Contoh:

```bash
sudo firewall-cmd --add-service=http
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload
```

Prinsip umum:

- tanpa `--permanent`, perubahan cenderung hanya runtime
- setelah perubahan permanent, lakukan `--reload`

## Zones

Zone adalah kumpulan policy yang diterapkan pada interface atau source tertentu.

Beberapa zone umum:

- `public`
- `home`
- `work`
- `internal`
- `trusted`
- `drop`

### Melihat Zone Tersedia

```bash
firewall-cmd --get-zones
```

### Melihat Default Zone

```bash
firewall-cmd --get-default-zone
```

### Ubah Default Zone

```bash
sudo firewall-cmd --set-default-zone=work
```

### Detail Zone

```bash
firewall-cmd --zone=public --list-all
```

## Services dan Ports

### Lihat Service yang Dikenal

```bash
firewall-cmd --get-services
```

### Detail Service

```bash
firewall-cmd --info-service=http
```

### Tambah Service

```bash
sudo firewall-cmd --add-service=http
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload
```

### Hapus Service

```bash
sudo firewall-cmd --remove-service=http
sudo firewall-cmd --permanent --remove-service=http
sudo firewall-cmd --reload
```

### Tambah Port

```bash
sudo firewall-cmd --add-port=8080/tcp
sudo firewall-cmd --permanent --add-port=8080/tcp
sudo firewall-cmd --reload
```

### Hapus Port

```bash
sudo firewall-cmd --remove-port=8080/tcp
sudo firewall-cmd --permanent --remove-port=8080/tcp
sudo firewall-cmd --reload
```

## Interface Assignment

### Lihat Interface dan Zone

```bash
firewall-cmd --get-active-zones
```

### Pindahkan Interface ke Zone

```bash
sudo firewall-cmd --zone=work --change-interface=enp0s3
sudo firewall-cmd --permanent --zone=work --change-interface=enp0s3
sudo firewall-cmd --reload
```

## Listing Rule

### Semua Rule pada Zone Aktif

```bash
firewall-cmd --list-all
```

### Semua Rule pada Zone Tertentu

```bash
firewall-cmd --zone=public --list-all
```

## Rich Rules

Rich rule dipakai untuk kontrol yang lebih detail.

Contoh:

```bash
sudo firewall-cmd --add-rich-rule='rule family="ipv4" source address="192.168.1.50" service name="ssh" accept'
```

Use case:

- izinkan service tertentu hanya dari IP tertentu
- tambahkan filtering yang lebih spesifik

## Masquerading dan Forwarding

### Enable Masquerade

```bash
sudo firewall-cmd --add-masquerade
sudo firewall-cmd --permanent --add-masquerade
sudo firewall-cmd --reload
```

Masquerading umum dipakai untuk:

- NAT
- host yang bertindak sebagai gateway

### Port Forwarding

Contoh:

```bash
sudo firewall-cmd --add-forward-port=port=8080:proto=tcp:toport=80
sudo firewall-cmd --permanent --add-forward-port=port=8080:proto=tcp:toport=80
sudo firewall-cmd --reload
```

## File dan Lokasi

Lokasi yang sering ditemui:

```text
/usr/lib/firewalld/services/
/etc/firewalld/services/
/usr/lib/firewalld/zones/
/etc/firewalld/zones/
```

Prinsip umum:

- `/usr/lib` biasanya untuk definisi bawaan vendor
- `/etc` untuk override lokal

## Troubleshooting

### Cek Status Dasar

```bash
firewall-cmd --state
firewall-cmd --list-all
firewall-cmd --get-active-zones
ss -tulpn
```

### Service Tidak Bisa Diakses

Checklist:

1. service benar-benar berjalan
2. service benar-benar listen di port yang benar
3. rule firewall sesuai
4. zone yang aktif benar
5. SELinux tidak memblokir

### Port Sudah Dibuka Tapi Masih Gagal

Curigai:

- service hanya listen di `127.0.0.1`
- interface berada di zone lain
- perubahan hanya runtime atau hanya permanent
- belum `reload`
- policy SELinux terkait port belum sesuai

### Sebelum Mengaktifkan Firewall di Server Remote

Pastikan akses SSH tetap diizinkan:

```bash
sudo firewall-cmd --permanent --add-service=ssh
sudo firewall-cmd --reload
```

## Common Mistakes

- membuka port tanpa memverifikasi apakah service benar-benar berjalan
- mengubah permanent config lalu lupa `reload`
- mengubah runtime config dan mengira perubahan akan persisten
- menjalankan lebih dari satu firewall manager tanpa rencana
- fokus ke firewall padahal problem ada pada service atau SELinux

## Command

```bash
systemctl status firewalld
firewall-cmd --state
firewall-cmd --list-all
firewall-cmd --get-active-zones
firewall-cmd --get-services
firewall-cmd --info-service=http
sudo firewall-cmd --add-service=http
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --add-port=8080/tcp
sudo firewall-cmd --permanent --add-port=8080/tcp
sudo firewall-cmd --reload
```
