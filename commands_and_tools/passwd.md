# `passwd`

**Pengertian**

`passwd` mengubah password user dan mengelola status password tertentu.

**Syntax**

```bash
passwd [OPTION]... [USER]
```

**Opsi penting**

- `-S`: tampilkan password status.
- `-l`: lock password login.
- `-u`: unlock password login.
- `-e`: expire password agar user mengganti saat login.

**Command umum**

```bash
passwd
sudo passwd alice
sudo passwd -S alice
sudo passwd -e alice
sudo passwd -l olduser
```

**Catatan sysadmin/security**

Lock password tidak selalu mematikan semua akses jika user masih punya SSH key, token, atau mekanisme auth lain. Audit semua jalur login.

