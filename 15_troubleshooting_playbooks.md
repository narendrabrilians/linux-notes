# Linux Troubleshooting Playbooks

## Ringkasan

Chapter ini berisi playbook troubleshooting Linux tingkat host.

Cakupan utama:

- metodologi troubleshooting
- playbook berdasarkan gejala
- playbook berdasarkan resource atau area sistem
- checklist cepat

## Prinsip Dasar

Troubleshooting yang baik biasanya mengikuti pola ini:

1. definisikan gejalanya dengan jelas
2. tentukan ruang lingkup masalah
3. cek hal paling dasar lebih dulu
4. kumpulkan bukti sebelum mengubah banyak hal
5. ubah satu variabel dalam satu waktu
6. verifikasi hasil setelah perubahan

## Pertanyaan Pertama yang Harus Dijawab

- Apa yang gagal?
- Sejak kapan gagal?
- Apakah semua user terdampak atau hanya satu user?
- Apakah semua service terdampak atau hanya satu service?
- Apakah masalah terjadi setelah perubahan tertentu?
- Apakah masalah bisa direproduksi?

## Playbook Umum

### Sistem Terasa Lambat

Mulai dari:

```bash
uptime
top
free -h
df -h
iostat
vmstat 1
```

Yang dicari:

- load average tinggi
- CPU penuh
- memory habis
- swap aktif berlebihan
- disk usage penuh
- disk I/O tinggi

### Service Gagal Start

Mulai dari:

```bash
systemctl status <service-name>
journalctl -u <service-name> -b
ss -tulpn
```

Yang dicari:

- syntax error pada config
- permission issue
- port conflict
- dependency service belum siap
- binary atau file config tidak ditemukan

### Tidak Bisa Login

Mulai dari:

```bash
id <username>
getent passwd <username>
passwd -S <username>
last
journalctl -b | grep -i ssh
```

Yang dicari:

- account lock
- shell tidak valid
- password expired
- policy PAM
- SSH config terlalu ketat

### Tidak Bisa Akses Network

Mulai dari:

```bash
ip a
ip r
ping -c 4 127.0.0.1
ping -c 4 <gateway-ip>
ping -c 4 8.8.8.8
getent hosts example.com
ss -tulpn
```

Urutan pikir cepat:

- loopback gagal: masalah lokal sistem
- gateway gagal: masalah interface atau link lokal
- internet IP gagal: masalah route atau upstream
- domain gagal tapi IP bisa: masalah DNS

### Disk Penuh

Mulai dari:

```bash
df -h
du -xh / | sort -h
du -xh /var | sort -h
find /var/log -type f -size +100M
```

Yang dicari:

- filesystem penuh
- log membesar
- backup lama
- cache package
- file sementara

### Tidak Bisa Boot Normal

Mulai dari:

```bash
journalctl -b -1
systemctl --failed
lsblk
cat /etc/fstab
```

Yang dicari:

- mount gagal
- service kritikal gagal
- UUID salah di `fstab`
- kernel panic atau initramfs issue

## Playbook Berdasarkan Area

### CPU

Command penting:

```bash
uptime
top
ps -eo pid,ppid,cmd,%mem,%cpu --sort=-%cpu | head
```

Tanyakan:

- process mana paling banyak memakai CPU?
- spike terus-menerus atau sesekali?
- ini workload normal atau tidak?

### Memory

Command penting:

```bash
free -h
top
cat /proc/meminfo
ps -eo pid,cmd,%mem --sort=-%mem | head
```

Tanyakan:

- memory benar-benar habis atau cache masih sehat?
- swap aktif berat?
- ada memory leak?

### Disk dan Filesystem

Command penting:

```bash
df -h
lsblk
mount
findmnt
dmesg | tail
```

Tanyakan:

- disk penuh atau inode penuh?
- device masih terdeteksi?
- filesystem read-only mendadak?

### Process dan Service

Command penting:

```bash
ps aux
pgrep <process-name>
systemctl status <service-name>
journalctl -u <service-name>
```

Tanyakan:

- process crash atau tidak pernah start?
- restart loop?
- ada dependency yang belum jalan?

### Permissions dan Access Control

Command penting:

```bash
ls -l
ls -Z
namei -l /path/to/file
id
getenforce
```

Tanyakan:

- ini permission UNIX biasa atau masalah SELinux?
- user yang dipakai service benar?
- parent directory bisa diakses?

## Log yang Paling Sering Dipakai

```bash
journalctl -b
journalctl -xe
journalctl -u nama-service
dmesg
```

Prinsip penting:

- baca log yang paling dekat dengan waktu kejadian
- jangan hanya baca error terakhir
- cari pola berulang

## Cara Berpikir Saat Mengisolasi Masalah

Pisahkan masalah menjadi lapisan:

1. hardware atau VM
2. kernel
3. filesystem
4. network
5. service
6. application config
7. permission dan policy

Semakin cepat kita tahu lapisan mana yang gagal, semakin cepat troubleshooting jadi efisien.

## Common Mistakes

- langsung restart tanpa membaca log
- mengubah banyak konfigurasi sekaligus
- fokus ke gejala terakhir dan lupa akar masalah
- mengira semua error jaringan adalah firewall
- mengira semua permission error adalah chmod/chown dan lupa SELinux

## Checklist Cepat

```bash
uptime
top
free -h
df -h
ip a
ip r
systemctl --failed
journalctl -b -p err
ss -tulpn
```
