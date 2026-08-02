# `kill`

**Pengertian**

`kill` mengirim signal ke process berdasarkan PID. Nama command-nya misleading: tidak selalu membunuh process. Signal bisa meminta process berhenti, reload config, interrupt, continue, atau dipakai untuk komunikasi sederhana antar process.

Process bisa menangani sebagian signal, tetapi tidak bisa menangkap atau mengabaikan `SIGKILL` dan `SIGSTOP`.

**Syntax**

```bash
kill [SIGNAL] PID...
```

**Signal penting**

- `TERM` atau `15`: minta process berhenti normal.
- `KILL` atau `9`: paksa kernel menghentikan process.
- `HUP` atau `1`: sering dipakai reload config pada daemon tertentu.
- `INT` atau `2`: mirip `Ctrl+C`.

**Command umum**

```bash
kill 1234
kill -TERM 1234
kill -HUP 1234
kill -KILL 1234
kill -l
kill -0 1234
```

**Catatan sysadmin/security**

Gunakan `SIGTERM` dulu. `SIGKILL` tidak memberi kesempatan cleanup, sehingga bisa meninggalkan lock file, partial write, atau state tidak rapi.

`kill -0 <PID>` tidak mengirim signal penghentian; ini hanya mengecek apakah process ada dan apakah caller punya permission untuk memberi signal.

**Workflow aman**

```bash
ps -p 1234 -o pid,ppid,user,stat,cmd
kill -TERM 1234
sleep 2
ps -p 1234
kill -KILL 1234
```

**Common mistakes**

- langsung memakai `kill -9`
- salah PID karena process sudah restart
- membunuh child process padahal parent/service manager akan membuatnya lagi
- tidak membaca log sebelum menghentikan service bermasalah
