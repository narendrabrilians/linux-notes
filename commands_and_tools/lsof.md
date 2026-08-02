# `lsof`

**Pengertian**

`lsof` menampilkan open files. Di Linux, banyak resource direpresentasikan sebagai file: regular file, directory, device, socket, pipe, shared library, dan deleted file yang masih dibuka process.

Tool ini sering dipakai untuk mencari process yang memakai port, mount point yang busy, file log yang sudah dihapus tapi masih menahan disk space, atau process yang membaca file tertentu.

**Syntax**

```bash
lsof [OPTION]...
```

**Opsi penting**

- `-i`: network files/socket.
- `-p PID`: filter process.
- `-u USER`: filter user.
- `+D DIR`: file terbuka di directory.

**Command umum**

```bash
lsof -i :80
lsof -iTCP -sTCP:LISTEN
lsof -p 1234
lsof +L1
lsof +D /var/log
sudo lsof /var/log/app.log
sudo lsof -u nginx
```

**Catatan sysadmin/security**

`lsof +L1` membantu menemukan deleted file yang masih menahan disk space karena process belum ditutup. Ini sering menjelaskan kasus `du` kecil tetapi `df` tetap penuh.

Untuk port:

```bash
sudo lsof -iTCP:443 -sTCP:LISTEN -nP
```

`-nP` mencegah DNS dan service-name lookup agar output cepat dan literal.

**Common mistakes**

- menjalankan tanpa sudo lalu mengira tidak ada process
- memakai `+D` pada directory sangat besar sehingga lambat
- tidak cek deleted file saat disk penuh
- lupa bahwa socket juga termasuk open file
