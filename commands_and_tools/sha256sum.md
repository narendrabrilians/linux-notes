# `sha256sum`

**Pengertian**

`sha256sum` menghitung atau memverifikasi SHA-256 digest file.

**Syntax**

```bash
sha256sum [OPTION]... [FILE]...
```

**Command umum**

```bash
sha256sum file.iso
sha256sum *.tar.gz > SHA256SUMS
sha256sum -c SHA256SUMS
```

**Catatan sysadmin/security**

Checksum memastikan integrity, bukan authenticity. Untuk authenticity, verifikasi signature dengan `gpg` atau mekanisme signing resmi vendor.

