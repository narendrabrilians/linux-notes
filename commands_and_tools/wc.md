# `wc`

**Pengertian**

`wc` menghitung line, word, byte, atau character.

**Syntax**

```bash
wc [OPTION]... [FILE]...
```

**Opsi penting**

- `-l`: line count.
- `-w`: word count.
- `-c`: byte count.
- `-m`: character count.

**Command umum**

```bash
wc file.txt
wc -l access.log
find . -type f | wc -l
grep -i "error" app.log | wc -l
```

**Catatan sysadmin/security**

Untuk counting hasil `find` yang aman terhadap newline dalam filename, gunakan `find ... -print0` dengan tool yang mendukung null delimiter.

