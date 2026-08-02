# `usermod`

**Pengertian**

`usermod` mengubah local user account yang sudah ada.

**Syntax**

```bash
usermod [OPTION]... LOGIN
```

**Opsi penting**

- `-aG GROUPS`: append supplementary groups.
- `-s SHELL`: ubah shell.
- `-L`: lock password.
- `-U`: unlock password.
- `-d HOME -m`: pindahkan home directory.

**Command umum**

```bash
sudo usermod -aG sudo alice
sudo usermod -s /usr/sbin/nologin appsvc
sudo usermod -L olduser
sudo usermod -d /srv/alice -m alice
```

**Catatan sysadmin/security**

Saat menambah group, pakai `-aG`, bukan hanya `-G`, agar group lama tidak terganti. User perlu login ulang agar group membership baru aktif.

