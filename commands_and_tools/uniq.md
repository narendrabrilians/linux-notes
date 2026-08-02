# `uniq`

**Pengertian**

`uniq` menghapus atau menghitung duplicate line yang berdekatan.

**Syntax**

```bash
uniq [OPTION]... [INPUT [OUTPUT]]
```

**Opsi penting**

- `-c`: count duplicate.
- `-d`: tampilkan hanya duplicate.
- `-u`: tampilkan hanya unique line.

**Command umum**

```bash
uniq sorted.txt
sort access.log | uniq -c
sort file.txt | uniq -d
sort file.txt | uniq -u
```

**Catatan sysadmin/security**

`uniq` biasanya dipakai setelah `sort`, karena duplicate yang tidak berdekatan tidak akan digabung.

