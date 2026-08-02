# `awk`

**Pengertian**

`awk` memproses text berbasis record dan field. Tool ini kuat untuk parsing output command, membuat report cepat, agregasi sederhana, filtering berdasarkan kolom, dan transformasi data text.

Secara default, record adalah line dan field dipisah whitespace. Untuk file seperti `/etc/passwd`, gunakan `-F:` agar delimiter sesuai.

**Syntax**

```bash
awk 'pattern { action }' FILE
```

**Konsep penting**

- `$1`, `$2`: field pertama, kedua.
- `$NF`: field terakhir.
- `NF`: jumlah field.
- `NR`: nomor record.
- `-F`: field separator.

**Command umum**

```bash
awk '{print $1}' file.txt
awk -F: '{print $1}' /etc/passwd
ps aux | awk '$3 > 50 {print $2, $3, $11}'
awk '{sum += $1} END {print sum}' numbers.txt
ss -tulpn | awk 'NR > 1 {print $1, $5, $7}'
```

**Catatan sysadmin/security**

`awk` bagus untuk data kolom yang stabil. Untuk format structured seperti JSON, gunakan parser JSON seperti `jq` agar tidak rapuh.

**Pattern penting**

```bash
awk 'NR == 1 {print}'
awk '$1 == "error" {print}'
awk 'BEGIN {FS=":"} {print $1}'
awk '{count[$1]++} END {for (x in count) print x, count[x]}'
```

**Common mistakes**

- parsing output yang kolomnya bisa bergeser
- lupa set delimiter dengan `-F`
- memakai `$10` pada data yang jumlah field-nya tidak konsisten
- memakai `awk` untuk JSON/YAML kompleks
