# SSH

## Ringkasan

Chapter ini membahas penggunaan SSH pada Linux.

Cakupan utama:

- akses remote dengan `ssh`
- otentikasi password dan public key
- konfigurasi client dan server
- transfer file dengan `scp` dan `sftp`
- tunneling dan port forwarding
- hardening dan troubleshooting

## Konsep

`SSH` atau Secure Shell adalah protokol untuk:

- remote terminal
- remote command execution
- secure file transfer
- tunneling traffic

Komponen utama:

- SSH client
- SSH server atau `sshd`

Port default:

```text
22/tcp
```

## Sintaks Dasar

### Connect ke Host

```bash
ssh user@host
ssh user@192.168.1.10
ssh root@example.com
```

### Connect ke Port Non-Default

```bash
ssh -p 2222 user@host
```

### Jalankan Command Remote

```bash
ssh user@host 'uptime'
ssh user@host 'systemctl status sshd'
```

## SSH Client

Sebagian besar sistem modern sudah memiliki SSH client.

Verifikasi:

```bash
ssh -V
```

## SSH Server

Pada sistem Linux, server SSH biasanya disediakan oleh OpenSSH.

### Install pada Debian atau Ubuntu

```bash
sudo apt update
sudo apt install openssh-server
```

### Verifikasi Service

```bash
systemctl status sshd
ss -tulpn | grep :22
```

Catatan:

- pada RHEL, Fedora, dan banyak distro lain, nama unit umumnya `sshd.service`
- pada Debian atau Ubuntu, nama unit yang umum adalah `ssh.service`

## Otentikasi

### Password Authentication

Client mengirim kredensial user melalui channel terenkripsi.

Kelemahan utama:

- rentan brute force jika password lemah
- kurang ideal untuk automation

### Public Key Authentication

Model ini memakai:

- private key pada client
- public key pada server

Keuntungan:

- lebih aman untuk akses admin
- cocok untuk automation
- tidak perlu mengetik password setiap kali

## SSH Key

### Generate Key

Ed25519:

```bash
ssh-keygen -t ed25519 -C "admin@example"
```

RSA:

```bash
ssh-keygen -t rsa -b 4096 -C "admin@example"
```

File yang umum dihasilkan:

```text
~/.ssh/id_ed25519
~/.ssh/id_ed25519.pub
```

Atau:

```text
~/.ssh/id_rsa
~/.ssh/id_rsa.pub
```

### File Penting

| File | Fungsi |
| --- | --- |
| `id_ed25519` atau `id_rsa` | private key |
| `id_ed25519.pub` atau `id_rsa.pub` | public key |
| `authorized_keys` | daftar public key yang diizinkan di server |
| `known_hosts` | catatan fingerprint host yang pernah dihubungi |

## Menyalin Public Key ke Server

### Menggunakan `ssh-copy-id`

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub user@host
```

### Manual

Tambahkan isi public key ke:

```text
~/.ssh/authorized_keys
```

Permission yang umum dipakai:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

## Konfigurasi Client

File konfigurasi client:

```text
~/.ssh/config
```

Contoh:

```sshconfig
Host web1
    HostName 192.168.1.10
    User admin
    Port 22
    IdentityFile ~/.ssh/id_ed25519
```

Setelah itu:

```bash
ssh web1
```

Permission file config:

```bash
chmod 600 ~/.ssh/config
```

## Konfigurasi Server

File utama:

```text
/etc/ssh/sshd_config
```

### Verifikasi Sebelum Restart

```bash
sudo sshd -t
```

### Restart Service

```bash
sudo systemctl restart sshd
```

Pada Debian atau Ubuntu, command yang setara biasanya:

```bash
sudo systemctl restart ssh
```

## Opsi `sshd_config` yang Sering Dipakai

### Nonaktifkan Root Login

```text
PermitRootLogin no
```

### Nonaktifkan Password Authentication

```text
PasswordAuthentication no
```

### Batasi User yang Boleh Login

```text
AllowUsers devops admin
```

### Ubah Port

```text
Port 2222
```

Catatan:

- mengganti port bukan pengganti hardening utama
- setelah mengubah port, firewall harus disesuaikan

## Hardening Dasar

Checklist umum:

- gunakan public key authentication
- nonaktifkan `PermitRootLogin`
- nonaktifkan `PasswordAuthentication` jika key-based login sudah teruji
- batasi user dengan `AllowUsers` atau `AllowGroups`
- aktifkan firewall
- gunakan `Fail2Ban` jika sesuai
- update OpenSSH secara rutin

## Known Hosts

Saat pertama kali terhubung ke host baru, client akan menyimpan fingerprint host di:

```text
~/.ssh/known_hosts
```

Ini dipakai untuk mendeteksi perubahan host identity dan mengurangi risiko man-in-the-middle.

## SCP

`scp` digunakan untuk copy file melalui SSH.

### Copy File ke Server

```bash
scp file.txt user@host:/home/user/
```

### Copy File dari Server

```bash
scp user@host:/var/log/syslog .
```

### Copy Direktori

```bash
scp -r project/ user@host:/var/www/
```

## SFTP

`sftp` adalah protokol file transfer berbasis SSH.

Masuk ke sesi `sftp`:

```bash
sftp user@host
```

Command umum:

```text
ls
cd
pwd
get file.txt
put file.txt
exit
```

## Port Forwarding

### Local Port Forwarding

Gunakan jika ingin mengakses service remote melalui port lokal.

```bash
ssh -L 8080:127.0.0.1:80 user@host
```

Arti:

- port lokal `8080`
- diteruskan ke `127.0.0.1:80` di host remote

### Remote Port Forwarding

Gunakan jika host remote perlu meneruskan port ke client lokal.

```bash
ssh -R 9090:127.0.0.1:3000 user@host
```

### Dynamic Port Forwarding

SOCKS proxy:

```bash
ssh -D 1080 user@host
```

## SSH Agent

`ssh-agent` menyimpan key di memory agar tidak perlu memasukkan passphrase berulang kali.

Tambahkan key:

```bash
ssh-add ~/.ssh/id_ed25519
```

Lihat key yang aktif:

```bash
ssh-add -l
```

## Troubleshooting

### Verifikasi Dasar

```bash
ping -c 4 host
ss -tulpn | grep :22
systemctl status sshd
ssh -v user@host
```

### Error: Connection Refused

Penyebab umum:

- service `sshd` tidak berjalan
- port salah
- service listen di interface yang tidak sesuai

### Error: Permission Denied

Penyebab umum:

- username salah
- key salah
- file `authorized_keys` salah isi
- permission `~/.ssh` atau `authorized_keys` salah
- `PasswordAuthentication` sudah dimatikan

### Error Setelah Ubah Config

Gunakan:

```bash
sudo sshd -t
journalctl -u sshd -b
```

### Key Tidak Dipakai

Gunakan verbose mode:

```bash
ssh -v user@host
```

Ini membantu melihat:

- key mana yang dicoba
- apakah server menerima key
- apakah fallback ke password terjadi

## Command

```bash
ssh user@host
ssh -p 2222 user@host
ssh user@host 'uptime'
ssh-keygen -t ed25519 -C "admin@example"
ssh-copy-id -i ~/.ssh/id_ed25519.pub user@host
ssh-add ~/.ssh/id_ed25519
scp file.txt user@host:/home/user/
scp -r project/ user@host:/var/www/
sftp user@host
ssh -L 8080:127.0.0.1:80 user@host
ssh -R 9090:127.0.0.1:3000 user@host
ssh -D 1080 user@host
```
