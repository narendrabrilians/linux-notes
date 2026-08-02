# `cat`

**Pengertian**

`cat` membaca file dan menulis isinya ke stdout. Cocok untuk file kecil atau menggabungkan beberapa file.

**Syntax**

```bash
cat [OPTION]... [FILE]...
```

**Opsi penting**

- `-n`: beri nomor semua line.
- `-A`: tampilkan karakter non-printing, tab, dan end-of-line.

**Command umum**

```bash
cat /etc/os-release
cat file1 file2 > combined.txt
cat -n script.sh
cat -A suspicious.txt
```

**Catatan sysadmin/security**

Untuk file besar, gunakan `less`, `head`, atau `tail`. Hindari `cat` file binary ke terminal karena bisa membuat output kacau.

