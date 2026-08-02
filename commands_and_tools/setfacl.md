# `setfacl`

**Pengertian**

`setfacl` mengubah Access Control List pada file atau directory. Tool ini dipakai saat permission owner/group/others terlalu kasar untuk kebutuhan akses tertentu.

**Syntax**

```bash
setfacl [OPTION]... ACL FILE...
```

**Command umum**

```bash
setfacl -m u:alice:r file.txt
setfacl -m g:developers:rwX project/
setfacl -R -m g:developers:rwX project/
setfacl -d -m g:developers:rwX project/
setfacl -b file.txt
```

**Catatan sysadmin/security**

Default ACL hanya berlaku untuk item baru di dalam directory. Untuk backup/migration, pastikan tool yang dipakai preserve ACL jika ACL penting.

