# `findmnt`

**Pengertian**

`findmnt` menampilkan mount tree dan mencari mount berdasarkan device, target, source, atau filesystem.

**Syntax**

```bash
findmnt [OPTION]... [TARGET]
```

**Opsi penting**

- `-t TYPE`: filter filesystem type.
- `-S SOURCE`: filter source.
- `-T PATH`: cari mount untuk path.
- `-J`: JSON output.

**Command umum**

```bash
findmnt
findmnt /
findmnt -T /var/log/app.log
findmnt -t xfs,ext4
findmnt -J
```

**Catatan sysadmin/security**

`findmnt -T <path>` sangat berguna untuk memastikan file berada di filesystem mana sebelum operasi cleanup, quota, atau incident collection.

