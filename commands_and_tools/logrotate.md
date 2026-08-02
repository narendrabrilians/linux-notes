# `logrotate`

**Pengertian**

`logrotate` mengelola rotation, compression, retention, dan post-rotate action untuk log file.

**Syntax**

```bash
logrotate [OPTION] CONFIG_FILE
```

**Command umum**

```bash
sudo logrotate -d /etc/logrotate.conf
sudo logrotate -f /etc/logrotate.conf
sudo logrotate -d /etc/logrotate.d/nginx
```

**Catatan sysadmin/security**

Gunakan `-d` untuk debug/dry-run. Pastikan permission log dan script `postrotate` aman karena sering berjalan sebagai root.

