# `stat`

**Pengertian**

`stat` menampilkan metadata file atau filesystem, termasuk inode, permission, owner, size, dan timestamp.

**Syntax**

```bash
stat [OPTION]... FILE...
```

**Opsi penting**

- `-c FORMAT`: custom output.
- `-f`: tampilkan status filesystem.
- `-L`: follow symbolic link.

**Command umum**

```bash
stat file.txt
stat -c "%n %U %G %a %s" file.txt
stat -f /
```

**Catatan sysadmin/security**

`stat` berguna untuk membedakan modification time (`mtime`), metadata change time (`ctime`), dan access time (`atime`). `ctime` bukan creation time pada Linux tradisional.

