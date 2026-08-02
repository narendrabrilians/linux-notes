# `getent`

**Pengertian**

`getent` mengambil entry dari Name Service Switch databases seperti `passwd`, `group`, `hosts`, dan `services`.

**Syntax**

```bash
getent DATABASE [KEY]
```

**Command umum**

```bash
getent passwd alice
getent group sudo
getent hosts example.com
getent services ssh
```

**Catatan sysadmin/security**

`getent` lebih akurat daripada membaca `/etc/passwd` saja pada sistem yang memakai LDAP, SSSD, atau identity provider lain.

