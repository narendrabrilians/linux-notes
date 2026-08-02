# `gpg`

**Pengertian**

`gpg` mengelola OpenPGP key, encryption, signing, dan signature verification. Dalam administrasi Linux, `gpg` sering dipakai untuk memverifikasi release artifact, package repository key, backup terenkripsi, dan file signature dari vendor.

Checksum membuktikan file tidak berubah dari nilai hash tertentu. Signature membuktikan file ditandatangani oleh private key yang sesuai dengan public key yang kamu percaya.

**Syntax**

```bash
gpg [OPTION]... [FILE]
```

**Command umum**

```bash
gpg --import vendor-key.asc
gpg --verify file.tar.gz.sig file.tar.gz
gpg --fingerprint KEYID
gpg --list-keys
gpg --armor --export KEYID
```

**Catatan sysadmin/security**

Verifikasi fingerprint key dari channel terpercaya. Signature valid hanya berarti file ditandatangani oleh key tersebut; trust key tetap harus dibangun.

**Workflow verifikasi artifact**

```bash
gpg --import vendor-key.asc
gpg --fingerprint KEYID
sha256sum -c SHA256SUMS
gpg --verify SHA256SUMS.sig SHA256SUMS
```

Urutan bisa berbeda tergantung vendor, tetapi prinsipnya sama: validasi key, validasi signature, lalu validasi checksum file.

**Common mistakes**

- import key tanpa verifikasi fingerprint
- percaya signature dari key yang salah
- hanya cek checksum dari halaman yang sama tanpa signature
- membagikan private key saat yang dibutuhkan adalah public key
