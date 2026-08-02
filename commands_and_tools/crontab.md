# `crontab`

**Pengertian**

`crontab` mengelola user cron table untuk menjalankan command terjadwal.

**Syntax**

```bash
crontab [OPTION]
```

**Opsi penting**

- `-e`: edit crontab.
- `-l`: list crontab.
- `-r`: remove crontab.
- `-u USER`: kelola crontab user tertentu, biasanya butuh root.

**Command umum**

```bash
crontab -l
crontab -e
sudo crontab -u app -l
sudo crontab -u app -e
```

**Catatan sysadmin/security**

Cron environment minimal. Gunakan absolute path, set `PATH` eksplisit jika perlu, redirect output ke log, dan pastikan script punya permission yang benar.

