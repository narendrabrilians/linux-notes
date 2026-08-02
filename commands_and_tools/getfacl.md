# `getfacl`

**Pengertian**

`getfacl` menampilkan Access Control List pada file atau directory. Output-nya menunjukkan owner, group, permission dasar, named user/group ACL, mask, dan default ACL jika ada.

**Syntax**

```bash
getfacl [OPTION]... FILE...
```

**Command umum**

```bash
getfacl file.txt
getfacl -p /srv/project
getfacl -R /srv/project
```

**Catatan sysadmin/security**

Cek `mask::` saat permission terlihat benar tetapi akses tetap gagal. Effective permission untuk named user/group bisa dibatasi oleh ACL mask.

