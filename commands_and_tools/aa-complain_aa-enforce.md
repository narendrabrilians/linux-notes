# `aa-complain` and `aa-enforce`

**Pengertian**

`aa-complain` memindahkan AppArmor profile ke complain mode. `aa-enforce` memindahkan profile ke enforce mode.

**Syntax**

```bash
aa-complain PROFILE
aa-enforce PROFILE
```

**Command umum**

```bash
sudo aa-complain /usr/sbin/nginx
sudo aa-enforce /usr/sbin/nginx
sudo systemctl reload apparmor
```

**Catatan sysadmin/security**

Complain mode berguna untuk troubleshooting dan profile development karena pelanggaran dicatat tetapi tidak diblokir. Jangan meninggalkan service penting dalam complain mode tanpa alasan jelas.

