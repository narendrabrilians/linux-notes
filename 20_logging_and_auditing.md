# Logging and Auditing

## Tujuan Belajar

Cakupan: logging dan auditing sebagai bagian penting dari operasi Linux.

Tujuannya:

- mengetahui tempat melihat log
- membedakan logging dan auditing
- membantu troubleshooting dan security review

## Logging vs Auditing

**Logging**

Logging fokus pada catatan aktivitas sistem dan aplikasi.

Contoh:

- service start gagal
- application error
- warning dari kernel

**Auditing**

Auditing fokus pada jejak aktivitas yang lebih sensitif terhadap security dan compliance.

Contoh:

- perubahan file penting
- usaha login gagal
- akses ke resource sensitif

## systemd Journal

Pada banyak distro modern, log sistem utama dapat dilihat dengan:

```bash
journalctl
```

Contoh yang sering dipakai:

```bash
journalctl -b
journalctl -b -1
journalctl -u sshd
journalctl -p err -b
```

Gunanya:

- troubleshooting boot
- melihat error service
- melihat urutan kejadian saat insiden

Catatan:

- pada beberapa distro, unit SSH server bernama `ssh.service`

## Log File Tradisional

Sebagian sistem dan aplikasi juga masih memakai file seperti:

```bash
/var/log/messages
/var/log/syslog
/var/log/auth.log
/var/log/secure
/var/log/dmesg
```

Lokasi spesifik tergantung distro.

## Command Penting

```bash
journalctl -b
journalctl -u nama-service
tail -f /var/log/syslog
tail -f /var/log/messages
dmesg
last
lastb
```

## Login Review

Melihat login sukses:

```bash
last
```

Melihat login gagal:

```bash
lastb
```

Ini berguna untuk:

- investigasi akses
- mendeteksi brute force
- troubleshooting login user

## auditd

`auditd` adalah framework auditing Linux yang umum dipakai untuk security monitoring dan compliance.

Perintah yang sering ditemui:

```bash
auditctl -l
ausearch
aureport
```

Contoh pertanyaan yang biasa dibantu oleh auditd:

- siapa mengubah file tertentu?
- siapa mencoba aksi sensitif?
- kapan kejadian terjadi?

## Kapan Audit Lebih Penting Daripada Log Biasa

Audit lebih penting saat:

- perlu chain of events yang lebih kuat
- perlu jejak aktivitas sensitif
- ada requirement compliance
- perlu investigasi incident

## Log Rotation

Tanpa rotasi, log dapat:

- memenuhi disk
- membuat troubleshooting makin sulit

Tool umum:

```bash
logrotate
```

Pertanyaan penting:

- berapa lama log disimpan?
- kapan di-rotate?
- apakah di-compress?

## Common Mistakes

- hanya melihat satu log source
- membaca log tanpa memperhatikan waktu kejadian
- menghapus log terlalu cepat
- lupa bahwa timezone memengaruhi investigasi
- tidak memonitor ukuran log

## Operational Notes

**Perbedaan praktis**

- log menjawab "apa yang terjadi menurut aplikasi atau service"
- audit menjawab "aksi sensitif apa yang diminta ke sistem"
- log sering dibuat oleh aplikasi
- audit lebih dekat ke kernel/security subsystem
- log cukup untuk banyak troubleshooting
- audit lebih cocok untuk accountability dan forensic timeline

**Journal persistence**

Pada beberapa sistem, journal bisa volatile dan hilang setelah reboot. Persistent journal biasanya memakai directory:

```bash
/var/log/journal
```

Cek ukuran journal:

```bash
journalctl --disk-usage
```

Contoh filter waktu dan priority:

```bash
journalctl -b -p warning
journalctl --since "1 hour ago"
journalctl -o short-iso
```

**Distro log location**

Lokasi umum:

- Debian/Ubuntu: `/var/log/syslog`, `/var/log/auth.log`
- RHEL/Fedora family: `/var/log/messages`, `/var/log/secure`
- systemd journal: bisa menjadi sumber utama atau berdampingan dengan rsyslog

Untuk container, aplikasi sering log ke stdout/stderr lalu dikumpulkan oleh runtime atau platform.

**auditd workflow**

Komponen penting:

- `auditd`: daemon yang menulis audit event ke disk
- `auditctl`: mengelola rule runtime
- `ausearch`: mencari event audit
- `aureport`: membuat report ringkas
- `/etc/audit/rules.d/`: lokasi umum rule persistent
- `/var/log/audit/audit.log`: lokasi log audit umum

Contoh rule:

```bash
auditctl -w /etc/passwd -p wa -k identity-change
auditctl -w /etc/sudoers -p wa -k sudoers-change
```

Cari event:

```bash
ausearch -k identity-change -i
ausearch -m USER_LOGIN -ts today
```

**Retention dan integrity**

Log security seperti auth log dan audit log harus dilindungi dari modifikasi tidak sah. Pada sistem penting, kirim log ke remote collector agar attacker tidak mudah menghapus jejak hanya dari host lokal.

Pertanyaan retention:

- berapa lama log disimpan?
- siapa yang boleh membaca log?
- apakah log dikompresi?
- apakah log dikirim ke centralized logging?
- apakah retention memenuhi kebutuhan operasi?

**Investigation workflow**

Urutan dasar saat menelusuri insiden:

```bash
date -Is
uptime
journalctl -b -p warning
last
lastb
ausearch -ts today -i
ss -tulpn
ps aux
```

Prinsip:

- catat timezone
- mulai dari waktu kejadian
- korelasikan banyak sumber log
- jangan menghapus atau rotate manual sebelum evidence diamankan
- salin log penting ke lokasi aman jika incident serius
