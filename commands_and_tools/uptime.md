# `uptime`

**Pengertian**

`uptime` menampilkan waktu sistem berjalan, jumlah user, dan load average 1, 5, 15 menit.

**Syntax**

```bash
uptime
```

**Command umum**

```bash
uptime
uptime -p
uptime -s
```

**Catatan sysadmin/security**

Load average perlu dibaca bersama jumlah CPU dan jenis bottleneck. Load tinggi tidak selalu CPU penuh; disk I/O wait juga bisa menaikkan load.

