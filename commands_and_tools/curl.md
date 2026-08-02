# `curl`

**Pengertian**

`curl` mentransfer data menggunakan URL. Umum untuk HTTP API, health check, download, dan debugging TLS.

**Syntax**

```bash
curl [OPTION]... URL
```

**Opsi penting**

- `-I`: ambil response header.
- `-L`: follow redirect.
- `-o FILE`: output ke file.
- `-sS`: silent tetapi tetap tampilkan error.
- `-k`: skip TLS verification, hanya untuk testing terbatas.
- `-H`: tambah header.
- `-d`: kirim request body.

**Command umum**

```bash
curl -I https://example.com
curl -L -o file.tar.gz https://example.com/file.tar.gz
curl -sS http://localhost:8080/health
curl -H "Authorization: Bearer TOKEN" https://api.example.com
```

**Catatan sysadmin/security**

Hindari `-k` di production karena mematikan validasi certificate. Jangan taruh token di shell history pada host shared.

