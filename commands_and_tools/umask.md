# `umask`

**Pengertian**

`umask` menentukan permission bit yang akan dimatikan saat file atau directory baru dibuat.

**Syntax**

```bash
umask [MODE]
```

**Nilai umum**

- `022`: file baru biasanya `644`, directory `755`.
- `027`: group read/execute, others tidak punya akses.
- `077`: hanya owner punya akses.

**Command umum**

```bash
umask
umask 027
umask 077
```

**Catatan sysadmin/security**

Untuk service yang membuat secret, backup, atau private data, `umask 077` sering lebih aman. Umask tidak menambah permission; ia mengurangi permission default.

