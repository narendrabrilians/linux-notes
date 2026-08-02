# `last`

**Pengertian**

`last` menampilkan riwayat login dari database seperti `/var/log/wtmp`.

**Syntax**

```bash
last [OPTION]... [USER]
```

**Command umum**

```bash
last
last alice
last reboot
last -n 20
```

**Catatan sysadmin/security**

`last` berguna untuk review login historis, tetapi bergantung pada integritas log lokal. Untuk investigasi serius, korelasikan dengan centralized logging.

