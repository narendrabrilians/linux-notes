# `file`

**Pengertian**

`file` mendeteksi tipe isi file berdasarkan magic bytes dan heuristic, bukan hanya ekstensi.

**Syntax**

```bash
file [OPTION]... FILE...
```

**Opsi penting**

- `-b`: brief output.
- `-i`: tampilkan MIME type.
- `-L`: follow symbolic link.

**Command umum**

```bash
file /bin/ls
file suspicious.bin
file -i index.html
file -L symlink
```

**Catatan sysadmin/security**

Jangan percaya ekstensi file. Saat triage file mencurigakan, gunakan `file`, `sha256sum`, dan analisis lebih lanjut tanpa langsung execute binary.

