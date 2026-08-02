# `pgrep` and `pkill`

**Pengertian**

`pgrep` mencari process berdasarkan pattern. `pkill` mengirim signal ke process yang match pattern.

**Syntax**

```bash
pgrep [OPTION]... PATTERN
pkill [OPTION]... PATTERN
```

**Opsi penting**

- `-a`: tampilkan full command line pada `pgrep`.
- `-f`: match full command line.
- `-u USER`: filter by user.
- `-x`: exact process name.
- `-l`: tampilkan process name.

**Command umum**

```bash
pgrep -a nginx
pgrep -u app -a python
pkill -TERM -x nginx
pkill -HUP -x nginx
pkill -u app -f "worker.py"
```

**Catatan sysadmin/security**

Gunakan `pgrep` dulu sebelum `pkill`. Pattern yang terlalu luas bisa mengenai process yang salah, terutama dengan `-f`.

