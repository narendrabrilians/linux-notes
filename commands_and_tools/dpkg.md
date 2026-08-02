# `dpkg`

**Pengertian**

`dpkg` adalah low-level package tool Debian. Ia mengelola file `.deb`, tetapi tidak otomatis menyelesaikan dependency seperti `apt`.

**Syntax**

```bash
dpkg [OPTION]... PACKAGE
```

**Command umum**

```bash
dpkg -l
dpkg -l | grep nginx
dpkg -L nginx
dpkg -S /usr/sbin/nginx
sudo dpkg -i package.deb
sudo apt -f install
```

**Catatan sysadmin/security**

Setelah `dpkg -i` gagal karena dependency, gunakan `apt -f install` dengan hati-hati untuk memperbaiki dependency dari repository yang aktif.

