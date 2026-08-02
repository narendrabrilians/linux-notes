# `rpm`

**Pengertian**

`rpm` adalah low-level package tool untuk paket `.rpm`. Ia berguna untuk query dan verifikasi package pada sistem keluarga RPM.

**Syntax**

```bash
rpm [OPTION]... PACKAGE
```

**Command umum**

```bash
rpm -qa
rpm -qa | grep nginx
rpm -ql nginx
rpm -qf /usr/sbin/nginx
rpm -V nginx
sudo rpm -i package.rpm
```

**Catatan sysadmin/security**

Untuk install/update normal, gunakan `dnf` agar dependency ditangani. `rpm -V` berguna untuk melihat file package yang berubah dari baseline package.

