# `ufw`

**Pengertian**

`ufw` adalah frontend firewall yang umum pada Ubuntu untuk mengelola rules secara sederhana.

**Syntax**

```bash
ufw [COMMAND]
```

**Command umum**

```bash
sudo ufw status verbose
sudo ufw allow 22/tcp
sudo ufw allow from 192.168.1.0/24 to any port 22 proto tcp
sudo ufw deny 23/tcp
sudo ufw enable
```

**Catatan sysadmin/security**

Sebelum enable firewall pada server remote, pastikan akses SSH yang benar sudah di-allow dan punya out-of-band access jika memungkinkan.

