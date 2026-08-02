# `wget`

**Pengertian**

`wget` adalah downloader non-interaktif untuk HTTP, HTTPS, dan FTP. Cocok untuk script dan download file sederhana.

**Syntax**

```bash
wget [OPTION]... URL
```

**Opsi penting**

- `-O FILE`: nama output.
- `-c`: continue partial download.
- `-q`: quiet.
- `--spider`: cek URL tanpa download.

**Command umum**

```bash
wget https://example.com/file.tar.gz
wget -O package.tar.gz https://example.com/file.tar.gz
wget -c https://example.com/big.iso
wget --spider https://example.com/health
```

**Catatan sysadmin/security**

Verifikasi checksum dan signature setelah download package atau binary. Jangan pipe installer dari internet ke shell tanpa review.

