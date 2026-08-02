# `apt`

**Pengertian**

`apt` adalah high-level package manager untuk Debian, Ubuntu, dan turunannya.

**Syntax**

```bash
apt [COMMAND] [PACKAGE]
```

**Command umum**

```bash
sudo apt update
sudo apt install nginx
sudo apt upgrade
sudo apt full-upgrade
sudo apt remove nginx
sudo apt purge nginx
apt search nmap
apt show openssh-server
```

**Catatan sysadmin/security**

`apt update` memperbarui metadata repository, bukan package. Untuk server produksi, review package yang akan berubah sebelum upgrade dan pastikan repository dipercaya.

