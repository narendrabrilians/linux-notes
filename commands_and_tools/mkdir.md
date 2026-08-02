# `mkdir`

**Pengertian**

`mkdir` membuat directory.

**Syntax**

```bash
mkdir [OPTION]... DIRECTORY...
```

**Opsi penting**

- `-p`: buat parent directory jika belum ada, tidak error jika sudah ada.
- `-m MODE`: set permission saat membuat directory.
- `-v`: tampilkan directory yang dibuat.

**Command umum**

```bash
mkdir logs
mkdir -p app/{bin,config,logs}
mkdir -m 750 secure-dir
```

**Catatan sysadmin/security**

Untuk directory yang menyimpan secret atau private key, permission umum adalah `700` atau `750`, tergantung kebutuhan group access.

