# Identity and Authentication

## Tujuan Belajar

Chapter ini membahas dasar identity and authentication pada Linux.

Fokusnya:

- memahami siapa user yang mengakses sistem
- bagaimana sistem memverifikasi identitas
- bagaimana authorization diterapkan
- mengenal komponen penting seperti PAM, LDAP, dan Kerberos

## Konsep Dasar

### Identity

Identity menjawab:

- siapa user ini?
- account apa yang dipakai?
- grup apa yang dimiliki?

Contoh sumber identity lokal:

- `/etc/passwd`
- `/etc/group`

### Authentication

Authentication menjawab:

- apakah user benar-benar orang atau sistem yang dia klaim?

Contoh metode:

- password
- SSH key
- certificate
- multi-factor authentication

### Authorization

Authorization menjawab:

- setelah login, apa yang boleh dilakukan?

Contoh:

- permission file
- group membership
- `sudo`
- policy SELinux

## Local Identity Files

File penting:

```bash
/etc/passwd
/etc/shadow
/etc/group
```

Melihat account lewat database sistem:

```bash
getent passwd
getent group
```

`getent` berguna karena bisa mengambil data baik dari sumber lokal maupun remote directory service.

## PAM

### Apa Itu PAM

PAM adalah Pluggable Authentication Modules.

PAM memungkinkan banyak service Linux memakai framework authentication yang sama.

Contoh service yang bisa memakai PAM:

- `login`
- `sshd`
- `sudo`
- `su`

### Lokasi Konfigurasi PAM

Biasanya berada di:

```bash
/etc/pam.d/
```

Contoh:

```bash
ls /etc/pam.d
```

### Mengapa PAM Penting

Dengan PAM, kita bisa mengatur:

- password quality
- account lockout
- MFA integration
- access restrictions

## LDAP

LDAP sering dipakai untuk central directory.

Gunanya:

- user tidak perlu dibuat satu per satu di setiap server
- identity dapat dikelola terpusat
- banyak sistem bisa berbagi account source yang sama

Command yang sering membantu troubleshooting:

```bash
getent passwd username
id username
```

Jika user dari LDAP tidak muncul, kemungkinan issue ada pada:

- konektivitas ke directory server
- konfigurasi NSS atau SSSD
- bind credentials

## Kerberos

Kerberos adalah protokol authentication berbasis ticket.

Tujuan utamanya:

- mengurangi pengiriman password berulang
- mendukung single sign-on pada environment enterprise

Istilah penting:

- KDC
- ticket
- principal

Kerberos umum ditemukan bersama:

- Active Directory
- LDAP-backed enterprise identity systems

## SSSD dan NSS

Pada banyak distro modern, integrasi identity enterprise sering melibatkan:

- NSS untuk name service lookup
- SSSD untuk cache dan komunikasi dengan backend identity

Command yang sering dipakai:

```bash
getent passwd username
id username
sssctl domain-list
sssctl user-checks username
```

## Password Policy

Hal yang biasanya diatur:

- minimum password length
- complexity
- password age
- account lockout

Sebagian aturan ini dapat diterapkan lewat:

- PAM modules
- `login.defs`
- `chage`

Contoh:

```bash
chage -l username
passwd -S username
```

## Multi-Factor Authentication

MFA menambah lapisan selain password.

Contoh:

- TOTP app
- hardware token
- smart card

Untuk server sensitif, MFA membantu menurunkan risiko credential compromise.

## Common Troubleshooting

### User Ada di LDAP Tapi Tidak Bisa Login

Cek:

```bash
getent passwd username
id username
journalctl -b | grep -i sssd
```

### `sudo` Gagal Padahal User Sudah Benar

Cek:

```bash
id username
sudo -l
visudo -c
```

### SSH Login Ditolak

Cek:

```bash
sshd -t
journalctl -u sshd
getent passwd username
```

Pada beberapa distro, unit SSH server bernama `ssh.service`.

### Password Expired

Cek:

```bash
chage -l username
passwd -S username
```

## Common Mistakes

- fokus hanya ke `/etc/passwd` dan lupa identity bisa datang dari LDAP
- edit file auth tanpa backup atau validasi
- mengubah PAM tanpa memahami dampaknya ke login
- menganggap authentication sama dengan authorization
