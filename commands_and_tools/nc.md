# `nc`

**Pengertian**

`nc` atau netcat membaca dan menulis data melalui TCP/UDP. Berguna untuk cek port, banner grabbing, dan testing koneksi sederhana.

**Syntax**

```bash
nc [OPTION]... HOST PORT
```

**Opsi penting**

- `-v`: verbose.
- `-z`: scan/connect tanpa kirim data.
- `-u`: UDP mode.
- `-l`: listen mode.
- `-w SEC`: timeout.

**Command umum**

```bash
nc -vz example.com 443
nc -vz 192.168.1.10 22
nc -u -vz 192.168.1.10 53
nc -l 8080
```

**Catatan sysadmin/security**

Varian netcat berbeda antar distro. Jangan membuka listener di server produksi tanpa kontrol firewall dan otorisasi.

