# `su`

**Pengertian**

`su` berpindah user atau menjalankan shell sebagai user lain.

**Syntax**

```bash
su [OPTION]... [USER]
```

**Opsi penting**

- `-`, `-l`: login shell, memuat environment target user.
- `-c COMMAND`: jalankan satu command.

**Command umum**

```bash
su -
su - app
su - app -c "whoami"
```

**Catatan sysadmin/security**

`su -` lebih bersih untuk administrasi karena environment mengikuti target user. Untuk audit dan least privilege, `sudo` biasanya lebih mudah dilacak.

