# `top`

**Pengertian**

`top` menampilkan process dan resource usage secara live. Tool ini berguna untuk triage cepat CPU, memory, load, zombie process, dan process yang berubah dinamis. Berbeda dari `ps`, tampilan `top` diperbarui berkala.

**Syntax**

```bash
top
```

**Shortcut penting**

- `P`: sort by CPU.
- `M`: sort by memory.
- `k`: kill process.
- `r`: renice process.
- `1`: tampilkan per-CPU.
- `q`: keluar.

**Command umum**

```bash
top
top -p 1234
top -u nginx
top -b -n 1
```

**Catatan sysadmin/security**

Untuk server produksi, hati-hati menggunakan fitur kill dari dalam `top`. Validasi PID dan process owner dulu.

**Field penting**

- `%CPU`: CPU usage process.
- `%MEM`: persentase memory resident.
- `RES`: resident memory.
- `VIRT`: virtual memory, tidak selalu berarti RAM terpakai.
- `S`: process state.
- `TIME+`: total CPU time.

**Workflow triage**

```bash
uptime
top
ps -eo pid,ppid,user,stat,%cpu,%mem,cmd --sort=-%cpu | head
ps -eo pid,ppid,user,stat,%cpu,%mem,cmd --sort=-%mem | head
```

**Common mistakes**

- panik karena `VIRT` besar
- membaca load average tanpa melihat jumlah CPU
- kill process tanpa cek apakah service manager akan restart loop
- tidak melihat I/O wait saat sistem lambat
