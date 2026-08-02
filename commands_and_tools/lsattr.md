# `lsattr`

**Pengertian**

`lsattr` menampilkan file attributes pada filesystem Linux tertentu.

**Syntax**

```bash
lsattr [OPTION]... FILE...
```

**Command umum**

```bash
lsattr file.txt
lsattr -a
lsattr -R /etc
```

**Catatan sysadmin/security**

Gunakan `lsattr` saat file tidak bisa diubah atau dihapus padahal permission tampak benar. Immutable flag sering menjadi penyebab.

