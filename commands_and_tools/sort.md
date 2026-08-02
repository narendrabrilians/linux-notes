# `sort`

**Pengertian**

`sort` mengurutkan line dari file atau stream.

**Syntax**

```bash
sort [OPTION]... [FILE]...
```

**Opsi penting**

- `-n`: numeric sort.
- `-r`: reverse.
- `-k`: sort by key/field.
- `-u`: unique output.
- `-h`: human-readable number sort pada GNU sort.

**Command umum**

```bash
sort names.txt
sort -n numbers.txt
sort -r file.txt
sort -k2 file.txt
du -h /var | sort -h
```

**Catatan sysadmin/security**

Locale mempengaruhi urutan. Untuk hasil reproducible di script, gunakan `LC_ALL=C sort`.

