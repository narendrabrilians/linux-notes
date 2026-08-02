# `tail`

**Pengertian**

`tail` menampilkan bagian akhir file atau mengikuti pertambahan file secara real-time.

**Syntax**

```bash
tail [OPTION]... [FILE]...
```

**Opsi penting**

- `-n N`: tampilkan N line terakhir.
- `-f`: follow file.
- `-F`: follow by name, tetap mengikuti setelah log rotation.

**Command umum**

```bash
tail /var/log/syslog
tail -n 100 app.log
tail -f app.log
tail -F /var/log/nginx/access.log
```

**Catatan sysadmin/security**

Untuk log service systemd, `journalctl -f -u <service>` sering lebih tepat dibanding tail file manual.

