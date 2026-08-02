# `head`

**Pengertian**

`head` menampilkan bagian awal file atau stream.

**Syntax**

```bash
head [OPTION]... [FILE]...
```

**Opsi penting**

- `-n N`: tampilkan N line pertama.
- `-c N`: tampilkan N byte pertama.

**Command umum**

```bash
head file.txt
head -n 20 app.log
ps aux | head
```

**Catatan sysadmin/security**

`head` berguna untuk preview file besar tanpa membuka semuanya. Untuk CSV/log, cek header dan format awal dulu sebelum parsing.

