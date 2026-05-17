# Processes and Signals

## Ringkasan

Chapter ini membahas process, scheduler basics, process inspection, priority, dan signal pada Linux.

Cakupan utama:

- atribut process
- process state
- `ps`, `top`, `pgrep`, `pkill`
- `nice` dan `renice`
- signal umum dan penggunaannya
- troubleshooting process

## Konsep

Process adalah instance program yang sedang berjalan.

Setiap process memiliki atribut penting seperti:

- `PID`
- `PPID`
- owner user
- owner group
- state
- priority
- memory dan CPU usage

## PID dan PPID

### PID

`PID` adalah Process ID.

### PPID

`PPID` adalah Parent Process ID.

Contoh:

```bash
ps -ef
ps -o pid,ppid,user,group,comm
```

## Melihat Process

### `ps`

Lihat process:

```bash
ps
ps aux
ps -ef
ps -eo pid,ppid,user,group,stat,comm
```

Contoh sortir CPU:

```bash
ps -eo pid,ppid,cmd,%mem,%cpu --sort=-%cpu | head
```

Contoh sortir memory:

```bash
ps -eo pid,ppid,cmd,%mem,%cpu --sort=-%mem | head
```

### `top`

Monitoring interaktif:

```bash
top
```

Gunakan untuk:

- melihat process berat
- melihat load
- melihat memory pressure

### `pgrep` dan `pkill`

Cari process:

```bash
pgrep nginx
pgrep -f python
```

Kirim signal berdasarkan nama:

```bash
pkill nginx
pkill -f python
```

## Process State

Beberapa state yang umum:

| State | Arti |
| --- | --- |
| `R` | running atau runnable |
| `S` | interruptible sleep |
| `D` | uninterruptible sleep |
| `T` | stopped |
| `Z` | zombie |

Contoh lihat state:

```bash
ps -eo pid,stat,comm
```

### Zombie

Zombie adalah process yang sudah selesai tetapi exit status-nya belum diambil oleh parent.

Biasanya butuh perhatian jika:

- jumlahnya banyak
- parent process tidak menangani child dengan benar

## Foreground dan Background

Topik detail job control ada di chapter terpisah, tetapi dari sudut process:

- foreground process menerima input terminal
- background process tetap berjalan tanpa mengunci prompt shell

Contoh:

```bash
sleep 60 &
jobs
```

## Prioritas Process

Linux mengenal konsep niceness.

Nilai `nice` yang lebih tinggi berarti process lebih "baik" ke process lain dan cenderung mendapat prioritas CPU lebih rendah.

### Menjalankan Process dengan Nice Tertentu

```bash
nice -n 10 command
```

### Mengubah Nice Process yang Sudah Jalan

```bash
renice 10 -p 1234
```

Catatan:

- menaikkan niceness biasanya bisa dilakukan user biasa pada process miliknya
- menurunkan niceness atau menaikkan prioritas biasanya butuh `root`

## Signal

Signal adalah mekanisme komunikasi sederhana ke process.

Signal umum:

| Signal | Fungsi umum |
| --- | --- |
| `SIGTERM` | meminta process berhenti secara normal |
| `SIGKILL` | menghentikan process secara paksa |
| `SIGINT` | interrupt, sering dari `Ctrl + C` |
| `SIGTSTP` | stop sementara, sering dari `Ctrl + Z` |
| `SIGCONT` | lanjutkan process yang terhenti |
| `SIGHUP` | hangup, kadang dipakai untuk reload |

## Mengirim Signal

### `kill`

Mengirim signal ke PID:

```bash
kill 1234
kill -TERM 1234
kill -KILL 1234
kill -9 1234
```

### `killall`

Mengirim signal berdasarkan nama process:

```bash
killall nginx
killall -TERM nginx
```

### `pkill`

```bash
pkill nginx
pkill -f app.py
```

## `SIGTERM` vs `SIGKILL`

### `SIGTERM`

Gunakan sebagai pilihan default.

Keuntungan:

- process punya kesempatan cleanup
- file dan resource bisa ditutup lebih rapi

### `SIGKILL`

Gunakan jika process tidak merespons `SIGTERM`.

Karakteristik:

- tidak bisa ditangkap oleh process
- kernel menghentikan process secara paksa

## `Ctrl + C` dan `Ctrl + Z`

### `Ctrl + C`

Biasanya mengirim `SIGINT` ke foreground process.

### `Ctrl + Z`

Biasanya mengirim `SIGTSTP` ke foreground process.

Untuk melanjutkan process yang di-suspend:

```bash
fg
bg
```

## Load Average

Load average menunjukkan jumlah rata-rata task yang:

- running
- runnable
- menunggu resource tertentu

Lihat dengan:

```bash
uptime
cat /proc/loadavg
```

Interpretasi load perlu mempertimbangkan jumlah CPU.

## Process Tree

Lihat hubungan parent-child:

```bash
pstree
pstree -p
```

Ini berguna untuk:

- melihat daemon hierarchy
- mencari parent process
- melihat child process yang dibuat service

## Troubleshooting

### Process Memakan CPU Tinggi

Cek:

```bash
top
ps -eo pid,ppid,cmd,%mem,%cpu --sort=-%cpu | head
```

### Process Memakan Memory Tinggi

```bash
free -h
top
ps -eo pid,ppid,cmd,%mem,%cpu --sort=-%mem | head
```

### Process Tidak Mau Berhenti

Urutan umum:

```bash
kill <pid>
kill -TERM <pid>
kill -KILL <pid>
```

### Service Crash Berulang

Cek:

```bash
systemctl status <service-name>
journalctl -u <service-name> -b
```

### Zombie Process

Cek:

```bash
ps -eo pid,ppid,stat,comm | grep ' Z'
```

Fokus utama biasanya parent process yang tidak me-reap child.

## Common Mistakes

- langsung memakai `kill -9`
- mengira load average sama dengan persen CPU
- salah membaca output `ps`
- membunuh process tanpa memahami parent-child relationship
- mengira semua process `D` state bisa segera dihentikan

## Command

```bash
ps aux
ps -ef
ps -eo pid,ppid,user,group,stat,comm
top
pgrep nginx
pkill nginx
kill 1234
kill -TERM 1234
kill -KILL 1234
nice -n 10 command
renice 10 -p 1234
uptime
cat /proc/loadavg
pstree -p
```
