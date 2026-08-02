# `tcpdump`

**Pengertian**

`tcpdump` menangkap dan menampilkan packet dari network interface menggunakan filter BPF. Tool ini dipakai untuk membuktikan apakah packet benar-benar keluar/masuk host, melihat handshake, DNS query, retransmission, reset, dan traffic yang tidak terlihat dari log aplikasi.

`tcpdump` bekerja pada packet level. Ia tidak otomatis mendekripsi TLS, tetapi tetap bisa menunjukkan IP, port, timing, TCP flags, ukuran packet, dan metadata koneksi.

**Syntax**

```bash
tcpdump [OPTION]... [FILTER]
```

**Opsi penting**

- `-i IFACE`: pilih interface.
- `-n`: numeric output.
- `-nn`: numeric host dan port.
- `-c N`: jumlah packet.
- `-w FILE`: tulis pcap.
- `-r FILE`: baca pcap.
- `-s 0`: capture full packet.
- `-A`: tampilkan payload ASCII.
- `-e`: tampilkan link-layer header.

**Command umum**

```bash
sudo tcpdump -i eth0 -nn
sudo tcpdump -i eth0 -nn port 53
sudo tcpdump -i eth0 -nn host 192.168.1.10
sudo tcpdump -i eth0 -c 100 -w capture.pcap
tcpdump -r capture.pcap -nn
sudo tcpdump -i any -nn tcp port 443
sudo tcpdump -i eth0 -nn 'host 192.168.1.10 and port 22'
sudo tcpdump -i eth0 -s 0 -w incident.pcap
```

**Catatan sysadmin/security**

Packet capture bisa berisi credential, token, cookie, internal hostname, IP private, dan data sensitif. Batasi scope, durasi, permission file, dan retention.

**Filter umum**

```bash
host 10.0.0.5
src host 10.0.0.5
dst host 10.0.0.5
port 53
tcp port 443
icmp
net 10.0.0.0/24
```

**Workflow troubleshooting koneksi**

```bash
sudo tcpdump -i any -nn 'host 10.0.0.5 and port 443'
curl -vk https://10.0.0.5/
```

Jika SYN keluar tetapi tidak ada SYN-ACK, cek network path/firewall. Jika SYN-ACK masuk lalu RST keluar, cek service atau TLS/application behavior.

**Common mistakes**

- capture di interface yang salah
- lupa `-nn` lalu output lambat karena DNS lookup
- capture terlalu luas dan menghasilkan file sangat besar
- membagikan pcap tanpa sanitasi data sensitif
