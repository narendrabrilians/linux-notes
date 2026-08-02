# `useradd`

**Pengertian**

`useradd` membuat local user account.

**Syntax**

```bash
useradd [OPTION]... LOGIN
```

**Opsi penting**

- `-m`: buat home directory.
- `-s SHELL`: set login shell.
- `-G GROUPS`: supplementary groups.
- `-r`: system account.
- `-d HOME`: custom home directory.

**Command umum**

```bash
sudo useradd -m -s /bin/bash alice
sudo useradd -r -s /usr/sbin/nologin appsvc
sudo useradd -m -G sudo alice
```

**Catatan sysadmin/security**

Set password atau SSH key setelah user dibuat. Untuk service account, gunakan shell `nologin` jika tidak perlu interactive login.

