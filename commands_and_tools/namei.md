# `namei`

**Pengertian**

`namei` menampilkan setiap komponen path dan permission-nya.

**Syntax**

```bash
namei [OPTION]... PATH
```

**Command umum**

```bash
namei /var/www/html/index.html
namei -l /var/www/html/index.html
namei -om /srv/app/config.yml
```

**Catatan sysadmin/security**

`namei -l` sangat berguna saat file permission benar tetapi akses tetap gagal karena parent directory tidak punya execute bit.

