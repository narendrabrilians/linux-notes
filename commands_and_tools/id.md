# `id`

**Pengertian**

`id` menampilkan UID, GID, dan group membership user.

**Syntax**

```bash
id [OPTION]... [USER]
```

**Opsi penting**

- `-u`: UID saja.
- `-g`: primary GID saja.
- `-G`: semua group ID.
- `-n`: tampilkan nama, bukan angka.

**Command umum**

```bash
id
id alice
id -u nginx
id -nG alice
```

**Catatan sysadmin/security**

Gunakan `id` saat troubleshooting permission. Jika user baru ditambahkan ke group, session lama mungkin belum memuat membership baru.

