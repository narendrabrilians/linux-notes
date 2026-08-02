# `vmstat`

**Pengertian**

`vmstat` menampilkan statistik virtual memory, process, CPU, swap, dan I/O secara periodik.

**Syntax**

```bash
vmstat [DELAY [COUNT]]
```

**Command umum**

```bash
vmstat
vmstat 1
vmstat 1 10
vmstat -s
```

**Catatan sysadmin/security**

Kolom penting: `r` untuk runnable process, `si/so` untuk swap in/out, `wa` untuk I/O wait. Abaikan sample pertama jika ingin kondisi interval saat ini.

