# `free`

**Pengertian**

`free` menampilkan ringkasan memory dan swap usage.

**Syntax**

```bash
free [OPTION]...
```

**Command umum**

```bash
free -h
free -m
free -h -s 2
```

**Catatan sysadmin/security**

Linux memakai memory kosong untuk cache. Fokus pada `available`, swap activity, dan gejala OOM, bukan hanya kolom `free`.

