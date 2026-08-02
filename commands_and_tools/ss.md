# `ss`

**Pengertian**

`ss` menampilkan socket statistics. Tool ini menggantikan banyak penggunaan `netstat` untuk melihat listening port, koneksi aktif, socket state, dan process yang memiliki socket.

Untuk troubleshooting service exposure, `ss` menjawab pertanyaan penting: service listen di port mana, address mana, protocol apa, dan process apa yang memilikinya.

**Syntax**

```bash
ss [OPTION]... [FILTER]
```

**Opsi penting**

- `-t`: TCP.
- `-u`: UDP.
- `-l`: listening.
- `-n`: numeric, tidak resolve nama.
- `-p`: tampilkan process.
- `-a`: semua socket.

**Command umum**

```bash
ss -tulpn
ss -ltnp
ss -tan state established
ss -o state established '( dport = :ssh or sport = :ssh )'
ss -ltnp 'sport = :443'
ss -tan state syn-sent
```

**Catatan sysadmin/security**

Gunakan `-n` agar output cepat dan tidak bergantung DNS. Untuk melihat process, biasanya perlu privilege root.

**Interpretasi listener**

- `127.0.0.1:PORT`: hanya listen di loopback, tidak bisa diakses langsung dari host lain.
- `0.0.0.0:PORT`: listen di semua IPv4 interface.
- `[::]:PORT`: listen di IPv6, tergantung config bisa mencakup IPv4 juga.

**Workflow cek service**

```bash
ss -tulpn
systemctl status app.service
sudo firewall-cmd --list-all
nmap -p <port> <server-ip>
```

**Common mistakes**

- melihat service running tetapi lupa cek address binding
- menjalankan tanpa sudo lalu PID/program tidak tampil
- lupa UDP saat service memakai UDP
- mengira port listen berarti firewall sudah membuka akses
