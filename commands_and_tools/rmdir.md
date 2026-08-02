# `rmdir`

**Pengertian**

`rmdir` menghapus directory kosong.

**Syntax**

```bash
rmdir [OPTION]... DIRECTORY...
```

**Opsi penting**

- `-p`: hapus parent directory yang ikut kosong.
- `-v`: verbose.

**Command umum**

```bash
rmdir empty-dir
rmdir -p project/old/empty
```

**Catatan sysadmin/security**

`rmdir` lebih aman dibanding `rm -r` saat hanya ingin menghapus directory kosong, karena tidak akan menghapus isi directory.

