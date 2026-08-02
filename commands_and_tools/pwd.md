# `pwd`

**Pengertian**

`pwd` menampilkan current working directory.

**Syntax**

```bash
pwd
```

**Command umum**

```bash
pwd
pwd -P
```

**Catatan sysadmin/security**

Gunakan `pwd` sebelum operasi destruktif seperti `rm -rf`, `chmod -R`, atau `chown -R`. `pwd -P` menampilkan physical path setelah resolving symbolic link.

