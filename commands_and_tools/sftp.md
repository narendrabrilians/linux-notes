# `sftp`

**Pengertian**

`sftp` adalah file transfer interaktif melalui SSH.

**Syntax**

```bash
sftp [USER@]HOST
```

**Command interaktif penting**

- `ls`, `pwd`: remote listing dan remote directory.
- `lls`, `lpwd`: local listing dan local directory.
- `get`: download.
- `put`: upload.
- `mkdir`: buat remote directory.
- `bye`: keluar.

**Command umum**

```bash
sftp user@server
sftp -P 2222 user@server
get remote.log
put local.txt
```

**Catatan sysadmin/security**

SFTP memakai SSH, bukan FTP biasa. Batasi user dengan permission, chroot, atau SFTP-only setup jika dipakai untuk file exchange.

