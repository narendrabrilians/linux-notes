# `scp`

**Pengertian**

`scp` menyalin file lewat SSH.

**Syntax**

```bash
scp [OPTION]... SOURCE DEST
```

**Opsi penting**

- `-P PORT`: port SSH.
- `-i KEY`: private key.
- `-r`: copy directory recursive.
- `-p`: preserve times dan modes.

**Command umum**

```bash
scp file.txt user@server:/tmp/
scp user@server:/var/log/app.log .
scp -P 2222 file.txt user@server:/tmp/
scp -r ./dir user@server:/tmp/
```

**Catatan sysadmin/security**

Untuk sinkronisasi directory besar, resume, dan delta transfer, `rsync -e ssh` biasanya lebih baik.

