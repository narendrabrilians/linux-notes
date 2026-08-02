# Boot Process and systemd

## Ringkasan

Cakupan: urutan boot Linux modern dan operasi dasar `systemd`.

Cakupan utama:

- firmware, bootloader, kernel, dan initramfs
- PID 1 dan peran `systemd`
- unit, target, service lifecycle, dan logging
- perintah dasar untuk inspeksi dan troubleshooting

## Gambaran Besar Boot Process

Urutan sederhana boot Linux modern:

```text
Firmware -> Bootloader -> Kernel -> initramfs -> systemd -> services -> login
```

Pada banyak sistem, firmware bisa berupa:

- BIOS
- UEFI

## Tahap 1: Firmware

**BIOS**

BIOS adalah firmware tradisional yang menginisialisasi hardware dasar dan mencari media boot.

**UEFI**

UEFI adalah penerus BIOS yang lebih modern.

Keunggulan umum UEFI:

- dukungan disk besar
- integrasi boot yang lebih modern
- dukungan Secure Boot

Dalam konteks admin Linux, yang paling penting adalah memahami bahwa firmware memulai proses awal dan menyerahkan kontrol ke bootloader.

## Tahap 2: Bootloader

Bootloader yang sangat umum di Linux adalah GRUB 2.

Tugas bootloader:

- menemukan kernel
- memilih entry boot
- memuat kernel dan initramfs
- meneruskan parameter kernel

Contoh parameter kernel yang sering terlihat:

- `ro`
- `quiet`
- `single`
- `systemd.unit=rescue.target`

## Tahap 3: Kernel

Setelah bootloader memuat kernel, kernel Linux mulai:

- inisialisasi memory
- deteksi hardware
- mount root filesystem awal
- menyiapkan environment kernel

Kernel kemudian membutuhkan cara untuk melanjutkan startup user space.

## Tahap 4: initramfs

`initramfs` adalah temporary root filesystem yang dipakai sangat awal saat boot.

Kegunaannya:

- menyediakan driver penting
- membantu mengenali storage yang kompleks
- memungkinkan root filesystem yang sebenarnya ditemukan dan di-mount

Ini sangat penting untuk kasus seperti:

- LVM
- RAID
- encrypted root filesystem

Jika root filesystem tidak bisa ditemukan, masalah sering ada pada:

- initramfs
- driver storage
- UUID atau config boot

## Tahap 5: Init System

Setelah kernel siap, Linux perlu memulai process pertama di user space.

Secara historis ini bisa berupa:

- SysV init
- Upstart
- systemd

Pada distro modern, process ini hampir selalu:

```text
systemd
```

Dan biasanya memiliki PID 1.

## Apa Itu systemd

`systemd` adalah init system dan service manager modern pada banyak distro Linux.

Tugas utamanya:

- memulai service
- mengelola dependency
- menangani target boot
- menyediakan logging melalui `journald`
- mengelola timer, mount unit, socket unit, dan lain-lain

## Unit di systemd

`systemd` mengelola berbagai jenis unit.

Beberapa yang paling sering dipakai:

| Unit Type | Fungsi |
| --- | --- |
| `.service` | Menjalankan service |
| `.socket` | Socket activation |
| `.target` | Kelompok state atau milestone boot |
| `.mount` | Mount point |
| `.timer` | Scheduler pengganti atau pelengkap cron |
| `.path` | Trigger berdasarkan perubahan path |

## Service Management Dasar

### Melihat Status Service

```bash
systemctl status sshd
systemctl status nama-service
```

Informasi yang biasanya terlihat:

- active atau inactive
- enabled atau disabled
- PID utama
- error terakhir
- log singkat

### Menjalankan Service

```bash
sudo systemctl start nginx
```

### Menghentikan Service

```bash
sudo systemctl stop nginx
```

### Restart Service

```bash
sudo systemctl restart nginx
```

### Reload Config

Jika service mendukung reload:

```bash
sudo systemctl reload nginx
```

## Enable dan Disable

### Enable saat Boot

```bash
sudo systemctl enable nginx
```

### Disable saat Boot

```bash
sudo systemctl disable nginx
```

### Enable Sekaligus Start

```bash
sudo systemctl enable --now nginx
```

## Melihat Service yang Gagal

```bash
systemctl --failed
```

Ini sangat berguna saat troubleshooting boot atau service startup.

## Melihat Semua Unit

```bash
systemctl list-units
systemctl list-units --type=service
systemctl list-unit-files
```

Bedanya:

- `list-units` menampilkan unit yang dikenal saat ini
- `list-unit-files` menampilkan file unit dan status enable-nya

## Targets di systemd

Target adalah cara `systemd` menyatakan state sistem.

Contoh target umum:

- `multi-user.target`
- `graphical.target`
- `rescue.target`
- `emergency.target`

### Hubungan dengan Runlevel Lama

Dalam banyak diskusi lama:

- runlevel 3 kira-kira setara `multi-user.target`
- runlevel 5 kira-kira setara `graphical.target`

### Melihat Default Target

```bash
systemctl get-default
```

### Mengubah Default Target

```bash
sudo systemctl set-default multi-user.target
```

## Rescue dan Emergency Mode

### `rescue.target`

Digunakan untuk mode pemulihan yang masih menyediakan service minimum dan biasanya shell root.

### `emergency.target`

Lebih minimal lagi.

Sering dipakai saat masalah boot sangat awal, mount issue, atau config penting rusak.

## Log dengan journalctl

Karena `systemd` terhubung erat dengan `journald`, command berikut sangat penting:

```bash
journalctl -b
journalctl -b -1
journalctl -u sshd
journalctl -u nama-service
journalctl -p err -b
```

Kegunaan:

- lihat log boot saat ini
- lihat log boot sebelumnya
- lihat log spesifik service
- fokus ke error

## Melihat Proses Boot

### Waktu Boot

```bash
systemd-analyze
```

## Operational Notes

**Dependency vs ordering**

Di systemd, dependency dan urutan start adalah dua hal berbeda.

- `Requires=` berarti unit lain dibutuhkan; jika dependency gagal, unit utama bisa ikut gagal.
- `Wants=` lebih longgar; dependency dicoba start, tetapi kegagalannya tidak selalu menggagalkan unit utama.
- `After=` hanya mengatur urutan start.
- `Before=` hanya mengatur unit ini harus start sebelum unit lain.

Kesalahan umum adalah mengira `After=network.target` otomatis membuat service bergantung pada network. Jika unit benar-benar butuh service lain, gunakan dependency yang sesuai dan pahami target yang dipakai distro.

**Runtime vs enabled**

`start` menjalankan service sekarang. `enable` membuat service otomatis start saat boot. Karena itu service bisa:

- running tetapi disabled
- stopped tetapi enabled
- failed walau enabled
- masked sehingga tidak bisa start

**Override yang aman**

Jangan edit unit file vendor langsung kecuali memang sedang membuat package. Gunakan drop-in override:

```bash
sudo systemctl edit nama-service
sudo systemctl daemon-reload
sudo systemctl restart nama-service
```

Lihat hasil gabungan unit:

```bash
systemctl cat nama-service
```

**Boot troubleshooting**

Urutan cek saat boot lambat atau gagal:

```bash
systemd-analyze
systemd-analyze blame
systemd-analyze critical-chain
systemctl --failed
journalctl -b -p warning
journalctl -b -u nama-unit
```

Yang dicari:

- unit gagal start
- dependency atau ordering salah
- mount dari `fstab` gagal
- service menunggu network/storage terlalu lama
- timeout karena device tidak muncul

Jika boot gagal setelah edit `fstab`, masuk rescue/emergency mode, remount root read-write jika perlu, perbaiki file, lalu test dengan `mount -a`.

**systemd timer**

Timer biasanya dipasangkan dengan service unit. Kelebihan timer dibanding cron:

- log masuk ke journal
- dependency systemd bisa dipakai
- bisa memakai calendar expression atau monotonic timer
- bisa catch up job yang terlewat dengan `Persistent=true`
- status dan history mudah dicek dengan `systemctl` dan `journalctl`

**Unit yang Paling Lambat**

```bash
systemd-analyze blame
```

**Dependency Boot**

```bash
systemd-analyze critical-chain
```

Ini berguna saat boot terasa lambat.

## Unit File

Unit file service biasanya berada di lokasi seperti:

```text
/usr/lib/systemd/system/
/lib/systemd/system/
/etc/systemd/system/
```

Prinsip umum:

- file vendor biasanya berada di `/usr/lib` atau `/lib`
- override lokal admin biasanya di `/etc/systemd/system`

## Override Unit

Daripada mengedit unit vendor langsung, lebih baik gunakan override:

```bash
sudo systemctl edit nginx
```

Ini membuat drop-in config yang lebih aman untuk maintenance karena tidak merusak file unit asli.

## Reload systemd Setelah Ubah Unit

Jika file unit berubah:

```bash
sudo systemctl daemon-reload
```

Lalu restart atau start ulang unit yang relevan.

## Contoh Service Sederhana

Misalnya kita punya script Python di `/opt/app/app.py`, service sederhana bisa tampak seperti:

```ini
[Unit]
Description=Example Python App
After=network.target

[Service]
ExecStart=/usr/bin/python3 /opt/app/app.py
Restart=on-failure
User=appuser

[Install]
WantedBy=multi-user.target
```

Setelah file dibuat:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now app.service
```

## systemd Timer

`systemd timer` adalah scheduler bawaan `systemd`.

Use case umum:

- penjadwalan task berbasis unit
- dependency yang terintegrasi dengan service
- logging melalui `journalctl`

## Common Troubleshooting

**Service Gagal Start**

Cek:

```bash
systemctl status nama-service
journalctl -u nama-service -b
```

Curigai:

- syntax config salah
- binary tidak ditemukan
- permission issue
- port conflict
- dependency belum siap

**Sistem Gagal Boot**

Cek:

```bash
journalctl -b -1
systemctl --failed
cat /etc/fstab
```

Masalah umum:

- mount gagal
- service kritis gagal
- root filesystem issue
- unit salah konfigurasi

**Service Tidak Auto-Start**

Cek:

```bash
systemctl is-enabled nama-service
systemctl status nama-service
```

## Common Mistakes

- mengedit file unit vendor langsung
- lupa `daemon-reload` setelah mengubah unit
- mengira `restart` dan `reload` itu sama
- tidak melihat `journalctl` saat service gagal
- hanya melihat gejala aplikasi, bukan status unit dan dependency

## Command Penting

```bash
systemctl status nama-service
systemctl start nama-service
systemctl stop nama-service
systemctl restart nama-service
systemctl reload nama-service
systemctl enable nama-service
systemctl disable nama-service
systemctl --failed
systemctl get-default
journalctl -b
journalctl -u nama-service
systemd-analyze
```

## Ringkasan Command

```bash
systemctl status nama-service
systemctl start nama-service
systemctl stop nama-service
systemctl restart nama-service
systemctl enable nama-service
systemctl disable nama-service
systemctl --failed
systemctl get-default
journalctl -b
journalctl -u nama-service
systemd-analyze
```
