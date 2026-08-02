# `dmesg`

**Pengertian**

`dmesg` menampilkan kernel ring buffer. Berguna untuk boot issue, driver, storage error, OOM, dan hardware event.

**Syntax**

```bash
dmesg [OPTION]...
```

**Opsi penting**

- `-T`: timestamp human-readable.
- `-w`: follow.
- `-l LEVEL`: filter log level.
- `--ctime`: format waktu ctime.

**Command umum**

```bash
dmesg
dmesg -T | tail
dmesg -T | grep -i error
dmesg -w
dmesg -l err,warn
```

**Catatan sysadmin/security**

Beberapa distro membatasi akses `dmesg` untuk non-root karena bisa membocorkan informasi kernel/address. Gunakan `journalctl -k` sebagai alternatif journal.

