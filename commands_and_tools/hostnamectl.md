# `hostnamectl`

**Pengertian**

`hostnamectl` menampilkan dan mengubah hostname serta metadata host pada sistem systemd.

**Syntax**

```bash
hostnamectl [COMMAND]
```

**Command umum**

```bash
hostnamectl
hostnamectl status
sudo hostnamectl set-hostname web01
```

**Catatan sysadmin/security**

Hostname yang konsisten membantu logging, monitoring, inventory, dan incident response. Pastikan DNS dan `/etc/hosts` selaras jika dibutuhkan.

