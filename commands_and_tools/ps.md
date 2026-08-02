# `ps`

**Pengertian**

`ps` menampilkan snapshot process yang sedang berjalan. Output `ps` bukan live view; ia memotret kondisi pada saat command dijalankan. Tool ini penting untuk melihat PID, PPID, user, state, command line, CPU, memory, dan hubungan process.

Untuk monitoring live gunakan `top`, `htop`, atau tool metrics. Untuk analisis cepat dan script, `ps` biasanya lebih stabil.

**Syntax**

```bash
ps [OPTION]...
```

**Opsi penting**

- `aux`: format BSD untuk semua process.
- `-ef`: format System V untuk semua process.
- `-o`: custom output column.
- `--sort`: sort output.

**Command umum**

```bash
ps aux
ps -ef
ps -eo pid,ppid,user,stat,%cpu,%mem,cmd --sort=-%cpu | head
ps -p 1234 -o pid,ppid,stat,cmd
ps -eo pid,ppid,stat,etime,user,cmd --sort=ppid
ps -eo pid,cmd,%mem --sort=-%mem | head
```

**Catatan sysadmin/security**

Untuk command line yang berisi secret, sadar bahwa argument process bisa terlihat oleh user tertentu melalui `ps` atau `/proc`. Hindari memasukkan password/token sebagai argument command.

**Process state umum**

- `R`: running atau runnable.
- `S`: sleeping.
- `D`: uninterruptible sleep, sering I/O wait.
- `T`: stopped/traced.
- `Z`: zombie.

**Common mistakes**

- mencari process dengan `ps aux | grep name` dan ikut menangkap process `grep`
- mengira `%CPU` selalu rata-rata jangka panjang
- tidak melihat PPID saat mencari process parent
- melewatkan state `D` saat troubleshooting hang
