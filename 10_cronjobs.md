# Cronjobs

## Ringkasan

Chapter ini membahas cron sebagai mekanisme penjadwalan task berbasis waktu di Linux.

Cakupan utama:

- format entry cron
- user crontab dan system-wide cron
- environment, logging, dan overlap
- troubleshooting dasar

## Apa Itu Cronjob

Cronjob adalah command atau script yang dijalankan otomatis berdasarkan jadwal tertentu.

Contoh use case:

- backup harian
- cleanup file sementara
- rotasi data
- scheduler aplikasi
- task monitoring sederhana

## Karakteristik

Cron tetap umum dipakai karena:

- sintaks sederhana
- tersedia luas pada sistem Unix-like
- cocok untuk task periodik ringan

## Cron Daemon

Process yang menjalankan penjadwalan ini biasanya bernama:

```text
crond
```

Tugasnya:

- membaca konfigurasi cron
- mengecek jadwal
- menjalankan command saat waktunya tiba

## Implementasi Cron yang Sering Ditemui

### Vixie Cron

Implementasi klasik yang sangat berpengaruh dan menjadi dasar banyak sistem lama.

### Cronie

Sering dipakai pada distro keluarga Red Hat dan membawa integrasi fitur tambahan seperti `anacron`.

### Anacron

Dirancang untuk job yang tetap perlu jalan walaupun sistem sempat mati saat jadwal lewat.

Ini berguna misalnya pada:

- laptop
- workstation
- server yang tidak selalu online

## User Crontab vs System-Wide Cron

### User Crontab

Setiap user bisa punya crontab sendiri.

Mengedit:

```bash
crontab -e
```

Melihat:

```bash
crontab -l
```

Menghapus:

```bash
crontab -r
```

### System-Wide Cron

Selain user crontab, sistem juga sering memakai:

```text
/etc/crontab
/etc/cron.d/
```

Perbedaannya:

- user crontab tidak menyebut field user
- system-wide cron biasanya menyebut user yang akan menjalankan job

## Lokasi yang Sering Ditemui

Beberapa lokasi umum:

```text
/etc/crontab
/etc/cron.d/
/var/spool/cron/
/var/spool/cron/crontabs/
```

Lokasi persis bergantung pada distro.

## Format Cron

Format standar lima field:

```text
* * * * * command
```

Urutannya:

```text
minute hour day_of_month month day_of_week command
```

## Arti Tiap Field

| Field | Nilai umum |
| --- | --- |
| minute | `0-59` |
| hour | `0-23` |
| day of month | `1-31` |
| month | `1-12` |
| day of week | `0-7` |

Catatan:

- pada banyak sistem, `0` dan `7` sama-sama berarti Minggu

## Contoh Jadwal

Jalankan tiap menit:

```text
* * * * * /path/to/script.sh
```

Jalankan tiap hari jam 03:00:

```text
0 3 * * * /path/to/backup.sh
```

Jalankan tiap Senin jam 02:30:

```text
30 2 * * 1 /path/to/report.sh
```

Jalankan tiap 5 menit:

```text
*/5 * * * * /path/to/check.sh
```

## Special Strings

Banyak implementasi cron mendukung shortcut:

```text
@reboot
@hourly
@daily
@weekly
@monthly
@yearly
```

Contoh:

```text
@daily /path/to/daily-task.sh
```

## Environment pada Cron

Ini bagian yang sangat sering membuat bingung.

Environment cron biasanya jauh lebih minimal dibanding shell interaktif.

Akibatnya, script yang berjalan baik secara manual bisa gagal di cron.

Masalah umum:

- `PATH` tidak lengkap
- shell berbeda
- working directory tidak seperti yang diasumsikan
- variable environment aplikasi tidak ada

Karena itu, best practice yang baik adalah:

- gunakan path absolut
- set environment penting secara eksplisit
- arahkan output ke log

Contoh:

```text
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
MAILTO=""
0 3 * * * /usr/local/bin/backup.sh >> /var/log/backup.log 2>&1
```

## Output dan Logging

Jika job menghasilkan output:

- output bisa dikirim sebagai email, tergantung konfigurasi sistem
- atau bisa diarahkan ke file log

Contoh:

```text
0 3 * * * /usr/local/bin/backup.sh >> /var/log/backup.log 2>&1
```

## Overlapping Jobs

Salah satu masalah cron yang paling sering adalah overlap.

Contoh:

- job dijadwalkan tiap 1 menit
- tetapi eksekusinya butuh 3 menit
- hasilnya beberapa instance berjalan bersamaan

Ini bisa merusak:

- backup
- import data
- proses database
- scheduler aplikasi

## Mencegah Overlap dengan `flock`

`flock` adalah cara umum untuk memberi lock agar hanya satu instance job yang jalan.

Contoh:

```text
* * * * * /usr/bin/flock -n /tmp/backup.lock /usr/local/bin/backup.sh
```

Arti:

- jika lock tersedia, job jalan
- jika lock sedang dipakai, job baru tidak dijalankan

Contoh lain dengan exit code khusus:

```text
* * * * * /usr/bin/flock -n -E 0 /tmp/task.lock /usr/local/bin/task.sh
```

## Praktik Nyata

### Backup Database Harian

```text
0 2 * * * /usr/local/bin/db-backup.sh >> /var/log/db-backup.log 2>&1
```

### Cleanup File Sementara

```text
30 1 * * * find /tmp/app-cache -type f -mtime +7 -delete
```

### Jalankan Scheduler Aplikasi

```text
* * * * * /usr/bin/flock -n /tmp/app-scheduler.lock /usr/bin/php /var/www/app/artisan schedule:run >> /var/log/app-scheduler.log 2>&1
```

## Security Notes

Cronjob sering berjalan tanpa interaksi manusia, jadi salah konfigurasi bisa berbahaya.

Perhatikan:

- file script harus punya permission yang benar
- jangan simpan secret sembarangan di command line
- gunakan path absolut
- pastikan script hanya writable oleh pihak yang tepat

Jika command memuat secret di baris cron, secret itu bisa terlihat oleh admin atau tooling tertentu. Lebih baik simpan di file config yang permission-nya ketat atau gunakan mekanisme secret yang lebih baik.

## Troubleshooting Cron

### Job Tidak Jalan Sama Sekali

Cek:

```bash
systemctl status cron
systemctl status crond
crontab -l
```

Tergantung distro, nama service bisa `cron` atau `crond`.

### Script Jalan Manual Tapi Gagal di Cron

Curigai:

- `PATH`
- shell environment
- permission
- working directory

Coba ubah script agar:

- pakai path absolut
- log output ke file
- tambahkan debug sementara

### Output Tidak Muncul

Pastikan output diarahkan dengan benar:

```text
>> /var/log/task.log 2>&1
```

### Job Tumpang Tindih

Gunakan:

```text
/usr/bin/flock -n /tmp/job.lock ...
```

## Cron vs systemd Timer

Cron cocok jika:

- jadwal sederhana
- task periodik ringan
- sintaks klasik lebih sesuai dengan kebutuhan

`systemd timer` cocok jika:

- butuh integrasi kuat dengan systemd
- butuh dependency service
- butuh logging dan state yang lebih rapi

Karena itu, memahami cron tetap penting, tetapi untuk beberapa workload modern, `systemd timer` bisa menjadi pilihan yang lebih kuat.

## Common Mistakes

- memakai path relatif
- mengira environment cron sama dengan shell biasa
- lupa logging
- tidak mencegah overlap
- menaruh task berat tiap menit tanpa memikirkan dampaknya

## Command Penting

```bash
crontab -e
crontab -l
crontab -r
systemctl status cron
systemctl status crond
```

## Ringkasan Command

```bash
crontab -e
crontab -l
crontab -r
systemctl status cron
systemctl status crond
```
