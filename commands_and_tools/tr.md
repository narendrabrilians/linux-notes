# `tr`

**Pengertian**

`tr` menerjemahkan, menghapus, atau memadatkan karakter dari stdin ke stdout.

**Syntax**

```bash
tr [OPTION]... SET1 [SET2]
```

**Opsi penting**

- `-d`: delete karakter.
- `-s`: squeeze repeated karakter.
- `-c`: complement set.

**Command umum**

```bash
echo "linux" | tr 'a-z' 'A-Z'
echo "LINUX" | tr 'A-Z' 'a-z'
echo "abc123" | tr -d '0-9'
cat file.txt | tr -s ' '
```

**Catatan sysadmin/security**

`tr` bekerja pada karakter stream, bukan field. Untuk parsing kolom, biasanya `awk` atau `cut` lebih jelas.

