# `cut`

**Pengertian**

`cut` mengambil bagian tertentu dari setiap line berdasarkan delimiter, field, byte, atau character.

**Syntax**

```bash
cut OPTION... [FILE]...
```

**Opsi penting**

- `-d CHAR`: delimiter.
- `-f LIST`: field list.
- `-c LIST`: character list.
- `--complement`: ambil selain field yang dipilih.

**Command umum**

```bash
cut -d: -f1 /etc/passwd
cut -d, -f1,3 data.csv
cut -c1-10 file.txt
```

**Catatan sysadmin/security**

`cut` cocok untuk delimiter sederhana. Untuk CSV kompleks dengan quote dan escape, gunakan parser CSV yang benar.

