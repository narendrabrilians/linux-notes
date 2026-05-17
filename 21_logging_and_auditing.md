# Logging and Auditing

## Tujuan Belajar

Chapter ini membahas logging dan auditing sebagai bagian penting dari operasi Linux.

Tujuannya:

- mengetahui tempat melihat log
- membedakan logging dan auditing
- membantu troubleshooting dan security review

## Logging vs Auditing

### Logging

Logging fokus pada catatan aktivitas sistem dan aplikasi.

Contoh:

- service start gagal
- application error
- warning dari kernel

### Auditing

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
