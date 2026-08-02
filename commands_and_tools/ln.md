# `ln`

**Pengertian**

`ln` membuat hard link atau symbolic link.

**Syntax**

```bash
ln [OPTION]... TARGET LINK_NAME
```

**Opsi penting**

- `-s`: buat symbolic link.
- `-f`: replace destination yang sudah ada.
- `-n`: perlakukan symlink ke directory sebagai symlink, bukan target directory.
- `-v`: verbose.

**Command umum**

```bash
ln file.txt hardlink.txt
ln -s /etc/nginx/nginx.conf nginx.conf
ln -sfn /opt/app/releases/v2 /opt/app/current
```

**Catatan sysadmin/security**

Hard link menunjuk inode yang sama dan biasanya tidak bisa lintas filesystem. Symlink menunjuk path. Periksa link dengan `ls -l` dan metadata dengan `stat`.

