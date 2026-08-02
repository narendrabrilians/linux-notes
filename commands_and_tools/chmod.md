# `chmod`

**Pengertian**

`chmod` mengubah permission mode file atau directory. Permission dasar Linux terdiri dari read, write, dan execute untuk owner, group, dan others. Pada directory, execute berarti user bisa masuk atau melewati directory tersebut, bukan menjalankan directory.

`chmod` tidak mengubah owner. Jika access gagal karena owner/group salah, gunakan `chown` atau perbaiki group membership.

**Syntax**

```bash
chmod [OPTION]... MODE FILE...
```

**Mode umum**

- `644`: file readable semua user, writable owner.
- `600`: file hanya owner read/write.
- `755`: directory atau executable umum.
- `700`: private directory atau private script.
- `u+x`: tambah execute untuk owner.
- `750`: owner full, group read/execute, others no access.
- `640`: owner read/write, group read, others no access.

**Symbolic mode**

```bash
chmod u+x script.sh
chmod g-w file.txt
chmod o-rwx secret.txt
chmod u=rw,g=r,o= file.conf
```

Symbolic mode lebih aman saat hanya ingin mengubah bit tertentu tanpa menebak seluruh mode numerik.

**Command umum**

```bash
chmod 644 file.conf
chmod 600 id_rsa
chmod 755 script.sh
chmod u+x script.sh
chmod -R u=rwX,g=rX,o= dir/
```

**Catatan sysadmin/security**

Hindari `chmod -R 777`. Permission terlalu longgar sering menyembunyikan akar masalah dan membuka risiko privilege abuse.

Untuk recursive directory tree, gunakan `X` agar execute hanya diterapkan ke directory dan file yang sudah executable:

```bash
chmod -R u=rwX,g=rX,o= /srv/app
```

Permission umum:

- SSH private key: `600`
- `.ssh` directory: `700`
- public web static file: `644`
- public web directory: `755`
- service private config: `640` atau `600`

**Common mistakes**

- memberi execute bit ke semua file biasa
- memakai `777` agar cepat selesai
- lupa directory butuh execute bit untuk traversal
- mengira permission UNIX cukup pada sistem dengan SELinux aktif
