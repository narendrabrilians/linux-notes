# `chattr`

**Pengertian**

`chattr` mengubah file attributes pada filesystem Linux tertentu. Attribute seperti immutable dan append-only dapat membatasi operasi meskipun permission UNIX terlihat mengizinkan.

**Syntax**

```bash
chattr [OPTION]... MODE FILE...
```

**Command umum**

```bash
sudo chattr +i file.txt
sudo chattr -i file.txt
sudo chattr +a audit.log
sudo chattr -a audit.log
```

**Catatan sysadmin/security**

`+i` dapat mencegah perubahan, rename, dan delete sampai attribute dilepas. Gunakan dengan dokumentasi yang jelas agar maintenance tidak membingungkan.

