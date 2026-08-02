# `htop`

**Pengertian**

`htop` adalah interactive process viewer yang lebih nyaman dari `top`, tetapi tidak selalu terpasang default.

**Syntax**

```bash
htop
```

**Command umum**

```bash
htop
htop -u nginx
htop -p 1234
```

**Catatan sysadmin/security**

`htop` bagus untuk operasi interaktif. Untuk script atau evidence collection, gunakan command non-interaktif seperti `ps`, `pidstat`, atau `top -b`.

