# `dnf`

**Pengertian**

`dnf` adalah package manager untuk Fedora, RHEL modern, CentOS Stream, dan distro keluarga RPM lain.

**Syntax**

```bash
dnf [COMMAND] [PACKAGE]
```

**Command umum**

```bash
sudo dnf check-update
sudo dnf install nginx
sudo dnf upgrade
sudo dnf remove nginx
dnf search nmap
dnf info openssh-server
dnf history
```

**Catatan sysadmin/security**

Gunakan `dnf history` untuk audit dan rollback terbatas. Pada enterprise system, perhatikan subscription, enabled repo, dan maintenance window.

