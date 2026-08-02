# `iostat`

**Pengertian**

`iostat` menampilkan CPU dan block device I/O statistics. Biasanya tersedia dari package `sysstat`.

**Syntax**

```bash
iostat [OPTION]... [INTERVAL [COUNT]]
```

**Command umum**

```bash
iostat
iostat -xz 1
iostat -xz 1 10
```

**Catatan sysadmin/security**

Perhatikan `%util`, `await`, `r/s`, `w/s`, dan throughput. Interpretasi tergantung storage backend: HDD, SSD, RAID, SAN, atau virtual disk.

