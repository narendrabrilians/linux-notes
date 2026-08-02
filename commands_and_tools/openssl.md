# `openssl`

**Pengertian**

`openssl` adalah toolkit TLS/SSL dan cryptography. Sering dipakai untuk cek certificate, membuat private key dan CSR, menguji TLS endpoint, generate random value, dan inspeksi chain certificate.

`openssl` sangat kuat tetapi opsinya luas. Untuk production PKI, ikuti policy organisasi dan praktik CA yang benar, bukan hanya contoh command cepat.

**Syntax**

```bash
openssl COMMAND [OPTIONS]
```

**Command umum**

```bash
openssl version
openssl x509 -in cert.pem -noout -text
openssl s_client -connect example.com:443 -servername example.com
openssl req -new -newkey rsa:3072 -nodes -keyout server.key -out server.csr
openssl rand -hex 32
openssl x509 -in cert.pem -noout -dates
openssl x509 -in cert.pem -noout -issuer -subject -ext subjectAltName
```

**Catatan sysadmin/security**

Jaga private key dengan permission ketat. Jangan membuat certificate parameter lama seperti RSA kecil atau hash lemah untuk sistem baru.

**Workflow cek TLS endpoint**

```bash
openssl s_client -connect example.com:443 -servername example.com </dev/null
openssl s_client -connect example.com:443 -servername example.com -showcerts </dev/null
```

Hal yang dicek:

- certificate belum expired
- hostname masuk ke SAN
- chain lengkap
- issuer sesuai ekspektasi
- protocol/cipher sesuai policy

**Common mistakes**

- lupa `-servername` sehingga SNI tidak dikirim
- menyimpan private key world-readable
- mengira certificate valid hanya karena bisa connect
- membuat CSR tanpa SAN untuk hostname modern
