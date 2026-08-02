# `ssh`

**Pengertian**

`ssh` membuka remote shell atau menjalankan command remote melalui koneksi terenkripsi. SSH juga menyediakan port forwarding, agent forwarding, file transfer transport, dan mekanisme authentication berbasis password, public key, certificate, atau integrasi lain.

Pada administrasi server, SSH adalah jalur manajemen kritikal. Hardening SSH harus menyeimbangkan keamanan, auditability, dan risiko lockout.

**Syntax**

```bash
ssh [OPTION]... [USER@]HOST [COMMAND]
```

**Opsi penting**

- `-p PORT`: port SSH.
- `-i KEY`: private key.
- `-L`: local port forwarding.
- `-R`: remote port forwarding.
- `-D`: dynamic SOCKS forwarding.
- `-o KEY=VALUE`: opsi client.

**Command umum**

```bash
ssh user@server
ssh -p 2222 user@server
ssh -i ~/.ssh/id_ed25519 user@server
ssh user@server "systemctl status nginx"
ssh -L 8080:127.0.0.1:80 user@server
ssh -vvv user@server
ssh -o IdentitiesOnly=yes -i ~/.ssh/id_ed25519 user@server
```

**Catatan sysadmin/security**

Validasi host key. Jangan abaikan warning known_hosts tanpa memahami risiko man-in-the-middle.

**File penting**

- `~/.ssh/config`: konfigurasi client per host.
- `~/.ssh/known_hosts`: host key yang pernah dipercaya.
- `~/.ssh/authorized_keys`: public key yang boleh login ke account.
- `/etc/ssh/sshd_config`: konfigurasi SSH server.

**Permission penting**

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub
chmod 600 ~/.ssh/authorized_keys
```

**Workflow debugging login**

```bash
ssh -vvv user@server
sudo journalctl -u sshd -b
sudo sshd -t
namei -l ~/.ssh/authorized_keys
```

**Common mistakes**

- menghapus host key warning tanpa verifikasi
- private key permission terlalu longgar
- `authorized_keys` atau parent directory writable oleh group/others
- mematikan password auth sebelum memastikan key login bekerja
- enable agent forwarding ke host yang tidak trusted
