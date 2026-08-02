# `sar`

**Pengertian**

`sar` membaca atau mengumpulkan historical system activity report dari sysstat.

**Syntax**

```bash
sar [OPTION]... [INTERVAL [COUNT]]
```

**Command umum**

```bash
sar
sar -u 1 5
sar -r
sar -n DEV
sar -d
```

**Catatan sysadmin/security**

`sar` sangat berguna setelah incident karena memberi historical CPU, memory, network, dan disk. Pastikan sysstat collection aktif sebelum dibutuhkan.

