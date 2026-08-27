# Linux Networking

## Ringkasan

Cakupan: konsep dan perintah dasar networking pada host Linux.

Cakupan utama:

- interface dan address
- route dan gateway
- DNS dan hostname
- socket dan port listening
- troubleshooting konektivitas

## Konsep Inti

**Interface**

Network interface adalah titik koneksi network pada sistem.

Contoh:

- `lo` untuk loopback
- `eth0`, `ens33`, `enp0s3` untuk interface kabel
- `wlan0` untuk wireless pada beberapa sistem

**IP Address**

IP address mengidentifikasi host pada jaringan.

Ada dua keluarga utama:

- IPv4
- IPv6

Contoh IPv4:

```text
192.168.1.10
```

Contoh IPv6:

```text
2001:db8::10
```

**CIDR Prefix**

CIDR menunjukkan berapa bit yang digunakan untuk network.

Contoh:

```text
192.168.1.10/24
```

Artinya:

- `24` bit untuk network
- sisanya untuk host

Pada `/24`, network yang umum adalah:

```text
192.168.1.0/24
```

**Default Gateway**

Default gateway adalah router yang digunakan saat target berada di luar subnet lokal.

Tanpa gateway yang benar, host biasanya hanya bisa berkomunikasi dalam subnet sendiri.

**DNS**

DNS menerjemahkan nama host menjadi IP address.

Contoh:

```text
example.com -> 93.184.216.34
```

Jika IP bisa di-ping tetapi domain tidak bisa di-resolve, masalahnya sering ada pada DNS, bukan koneksi fisik.

## Melihat Konfigurasi Network

**Melihat Interface dan Address**

```bash
ip addr
```

Atau bentuk singkat:

```bash
ip a
```

Hal penting yang biasanya dilihat:

- nama interface
- status `UP` atau `DOWN`
- IPv4 dan IPv6 address
- prefix seperti `/24`

**Menampilkan Interface Saja**

```bash
ip link
```

Contoh informasi yang berguna:

- interface aktif atau tidak
- MAC address
- status link

**Mengaktifkan atau Menonaktifkan Interface**

```bash
sudo ip link set enp0s3 up
sudo ip link set enp0s3 down
```

Gunakan hati-hati, terutama jika sedang terhubung ke server remote.

## Melihat Routing Table

```bash
ip route
```

Atau:

```bash
ip r
```

Contoh output sederhana:

```text
default via 192.168.1.1 dev enp0s3
192.168.1.0/24 dev enp0s3 proto kernel scope link src 192.168.1.10
```

Interpretasi:

- `default via 192.168.1.1` berarti semua traffic ke luar subnet dikirim ke gateway `192.168.1.1`
- route kedua berarti jaringan lokal langsung terhubung ke `enp0s3`

## DNS dan Name Resolution

**Menguji DNS Resolution**

```bash
getent hosts example.com
```

Atau:

```bash
host example.com
nslookup example.com
```

**Resolver Configuration**

Pada banyak sistem, resolver dapat dilihat di:

```bash
cat /etc/resolv.conf
```

Pada sistem modern dengan `systemd-resolved`, gunakan:

```bash
resolvectl status
```

**Hostname**

Melihat hostname:

```bash
hostname
hostnamectl
```

Mengubah hostname:

```bash
sudo hostnamectl set-hostname app-server-01
```

## Menguji Konektivitas

**Ping**

```bash
ping 8.8.8.8
ping example.com
```

Gunakan `Ctrl + C` untuk berhenti, atau:

```bash
ping -c 4 8.8.8.8
```

Interpretasi cepat:

- IP bisa di-ping, domain gagal: curiga DNS
- localhost bisa, gateway gagal: curiga link lokal atau interface
- gateway bisa, internet gagal: curiga route upstream atau firewall luar

**Trace Route**

```bash
traceroute example.com
```

Jika belum ada:

```bash
tracepath example.com
```

Ini membantu melihat di hop mana traffic mulai gagal atau lambat.

## Melihat Socket dan Port yang Listen

**Menggunakan `ss`**

`ss` adalah tool modern untuk melihat socket network.

```bash
ss -tulpen
```

Arti opsi umum:

- `-t` TCP
- `-u` UDP
- `-l` listening
- `-p` process
- `-n` numeric
- `-e` detail tambahan

Contoh penggunaan:

```bash
ss -tln
ss -tulpn
ss -tunap
```

Ini sangat penting saat troubleshooting service yang "jalan" tetapi tidak benar-benar listen di interface atau port yang diharapkan.

### Alternatif Lama

```bash
netstat -tulpn
```

`netstat` masih sering ditemukan di tutorial lama, tetapi `ss` lebih umum dipakai pada sistem modern.

## ARP dan Neighbor Table

Untuk melihat neighbor table:

```bash
ip neigh
```

Ini membantu melihat mapping IP ke MAC pada jaringan lokal.

## NetworkManager

Pada distro desktop dan beberapa server, `NetworkManager` sering dipakai untuk mengelola koneksi.

**Melihat Device**

```bash
nmcli device status
```

**Melihat Connection Profile**

```bash
nmcli connection show
```

**Melihat Detail Connection**

```bash
nmcli connection show "Wired connection 1"
```

`nmcli` penting karena pada banyak sistem perubahan network tidak lagi dilakukan manual satu per satu dengan command `ip`, tetapi melalui connection profile.

## File Konfigurasi yang Sering Ditemui

Tergantung distro dan stack yang dipakai, beberapa file atau tool umum adalah:

- `/etc/hosts`
- `/etc/resolv.conf`
- `hostnamectl`
- `nmcli`
- Netplan pada Ubuntu Server modern
- script interface tradisional pada distro lama

## Troubleshooting Dasar

### Checklist Cepat

1. Apakah interface `UP`?
2. Apakah IP address benar?
3. Apakah default route ada?
4. Apakah DNS resolver benar?
5. Apakah service benar-benar listen?
6. Apakah firewall mengizinkan traffic?
7. Apakah SELinux atau policy lain ikut membatasi service?

### Urutan Troubleshooting yang Praktis

#### 1. Cek Interface

```bash
ip a
ip link
```

#### 2. Cek Route

```bash
ip r
```

#### 3. Cek DNS

```bash
getent hosts example.com
resolvectl status
```

#### 4. Cek Socket Listening

```bash
ss -tulpn
```

#### 5. Cek Firewall

Lihat chapter firewall:

- `12_firewalls.md`

#### 6. Cek Akses dari Host Lain

Jika service listen hanya pada `127.0.0.1`, host lain tidak akan bisa terhubung walaupun port terlihat "open" secara lokal.

## Common Mistakes

### Salah Mengira DNS sebagai Masalah Internet

Kasus umum:

- `ping 8.8.8.8` berhasil
- `ping example.com` gagal

Itu biasanya berarti koneksi network ada, tetapi DNS bermasalah.

### Service Listen di Loopback Saja

Contoh:

- aplikasi bind ke `127.0.0.1:8080`
- admin berharap client lain bisa akses

Akibatnya:

- lokal bisa
- remote gagal

### Gateway Tidak Ada

Interface bisa memiliki IP, tetapi tanpa default route sistem tetap gagal menjangkau jaringan luar subnet.

### Fokus ke Firewall Terlalu Cepat

Kadang problem utama justru:

- service belum listen
- hostname salah
- route salah
- DNS gagal

## Security Notes

- Jangan sembarang membuka port hanya karena service gagal diakses.
- Verifikasi dulu apakah service memang perlu dibuka ke jaringan lain.
- Untuk akses remote yang aman, lihat `11_ssh.md`.
- Untuk filtering traffic, lihat `12_firewalls.md`.
- Untuk pembatasan policy service di sistem berbasis SELinux, lihat `13_selinux.md`.

## Ringkasan Command

```bash
ip a
ip link
ip r
ip neigh
ping -c 4 8.8.8.8
getent hosts example.com
resolvectl status
hostnamectl
ss -tulpn
nmcli device status
nmcli connection show
```

## Operational Notes

**TCP dan UDP**

TCP adalah connection-oriented protocol. Ia punya handshake, sequencing, retransmission, dan state seperti `LISTEN`, `ESTABLISHED`, `TIME-WAIT`, atau `SYN-SENT`.

UDP adalah connectionless protocol. Tidak ada handshake TCP, sehingga troubleshooting biasanya melihat apakah packet keluar/masuk dan apakah aplikasi merespons.

Contoh service umum:

- SSH: TCP 22
- HTTP: TCP 80
- HTTPS: TCP 443
- DNS: UDP 53 dan TCP 53
- NTP: UDP 123

**MTU**

MTU adalah ukuran packet maksimum pada link. MTU mismatch bisa menyebabkan koneksi terlihat sebagian jalan tetapi gagal untuk transfer tertentu, terutama pada VPN, tunnel, atau cloud network.

Gejala umum:

- ping kecil sukses, transfer besar gagal
- TLS handshake hang
- koneksi lewat VPN tidak stabil

**DNS resolution path**

`getent hosts` mengikuti NSS configuration sistem, sehingga lebih mendekati perilaku aplikasi dibanding hanya query DNS langsung. `dig` berguna untuk query DNS server secara eksplisit.

Urutan resolusi nama dipengaruhi `/etc/nsswitch.conf`. Contoh umum:

```text
hosts: files dns
```

Artinya sistem cek `/etc/hosts` dulu, lalu DNS. Pada sistem dengan `systemd-resolved`, `/etc/resolv.conf` bisa berupa symlink atau stub resolver.

**Troubleshooting tambahan**

```bash
ip route get <target-ip>
ip neigh
ss -tan state syn-sent
tcpdump -i any -nn host <target-ip>
dig @<dns-server> example.com
```

Bedakan tiga sudut pandang:

- local host: service listen atau tidak
- same subnet: routing dan L2 path lokal
- remote network: firewall, NAT, routing antar network, security group, load balancer

Jika service bisa diakses dari host lokal tetapi tidak dari luar, cek binding address dengan `ss -tulpn`, firewall host, firewall network, dan route balik.

**Evidence checklist**

Saat incident network, simpan bukti minimal:

```bash
ip -br addr
ip route
ip neigh
ss -tulpn
resolvectl status
journalctl -u NetworkManager -b
```

Jika sistem tidak memakai NetworkManager atau `systemd-resolved`, gunakan tool yang sesuai seperti `networkctl`, log service network distro tersebut, dan isi `/etc/resolv.conf`.
