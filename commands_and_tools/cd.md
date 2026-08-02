# `cd`

**Pengertian**

`cd` adalah shell builtin untuk berpindah current working directory.

**Syntax**

```bash
cd [DIRECTORY]
```

**Command umum**

```bash
cd /etc
cd ..
cd ~
cd -
cd /var/log
```

**Catatan sysadmin/security**

`cd -` kembali ke directory sebelumnya. Dalam script, validasi hasil `cd` sebelum menjalankan command lanjutan: `cd "$dir" || exit 1`.

