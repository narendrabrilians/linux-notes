# `firewall-cmd`

**Pengertian**

`firewall-cmd` mengelola firewalld, umum pada RHEL/Fedora family. Firewalld memakai konsep zone, service, port, rich rule, runtime config, dan permanent config.

Zone menggambarkan tingkat trust network interface atau source. Rule bisa aktif hanya runtime, atau disimpan permanent agar bertahan setelah reload/reboot.

**Syntax**

```bash
firewall-cmd [OPTION]...
```

**Command umum**

```bash
sudo firewall-cmd --state
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --list-all
sudo firewall-cmd --add-service=https --permanent
sudo firewall-cmd --reload
sudo firewall-cmd --add-port=8080/tcp --permanent
sudo firewall-cmd --zone=public --list-all
sudo firewall-cmd --runtime-to-permanent
```

**Catatan sysadmin/security**

Bedakan runtime dan permanent config. Rule tanpa `--permanent` hilang setelah reload/reboot; rule permanent perlu `--reload` agar aktif.

**Workflow aman remote server**

```bash
sudo firewall-cmd --add-service=ssh
sudo firewall-cmd --add-service=ssh --permanent
sudo firewall-cmd --list-all
sudo firewall-cmd --reload
```

Pastikan SSH tetap diizinkan sebelum reload atau enable firewall policy ketat.

**Common mistakes**

- menambah rule permanent tetapi lupa reload
- menambah rule runtime lalu hilang setelah reboot
- salah zone/interface
- membuka port custom padahal firewalld service definition sudah tersedia
