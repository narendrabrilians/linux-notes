# `less`

**Pengertian**

`less` adalah pager untuk membaca output atau file panjang secara interaktif.

**Syntax**

```bash
less [OPTION]... FILE...
```

**Navigasi penting**

- `Space`: maju satu page.
- `b`: mundur satu page.
- `/pattern`: search ke depan.
- `n`: match berikutnya.
- `N`: match sebelumnya.
- `q`: keluar.

**Command umum**

```bash
less /var/log/syslog
journalctl -u sshd | less
less +F app.log
```

**Catatan sysadmin/security**

`less +F` mirip `tail -f` tetapi bisa keluar dari follow mode dengan `Ctrl+C` untuk search isi buffer.

