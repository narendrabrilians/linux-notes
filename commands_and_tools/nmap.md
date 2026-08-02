# `nmap`

**Pengertian**

`nmap` adalah network exploration dan security/port scanner. Tool ini dipakai untuk inventory, validasi exposure service, audit firewall, service/version detection, dan reconnaissance pada scope yang sah.

Nmap mengirim packet dengan teknik tertentu untuk menyimpulkan apakah host up, port terbuka, service apa yang berjalan, dan kadang OS atau karakteristik firewall. Hasil scan adalah indikasi teknis, bukan kebenaran absolut; firewall, rate limit, NAT, load balancer, dan IDS/IPS bisa mempengaruhi hasil.

**Syntax**

```bash
nmap [SCAN TYPE] [OPTIONS] TARGET
```

**Opsi penting**

- `-sS`: TCP SYN scan, biasanya butuh privilege.
- `-sT`: TCP connect scan.
- `-sV`: detect service/version.
- `-O`: OS detection, biasanya butuh privilege.
- `-Pn`: anggap host up, skip host discovery.
- `-p`: pilih port.
- `-oA`: output normal, grepable, dan XML sekaligus.
- `--script`: jalankan NSE script.
- `-sn`: host discovery tanpa port scan.
- `-T0` sampai `-T5`: timing template.
- `--top-ports N`: scan N port paling umum.
- `--reason`: tampilkan alasan status port.

**Status port**

- `open`: service menerima koneksi.
- `closed`: host merespons, tetapi tidak ada service pada port itu.
- `filtered`: packet diblokir atau tidak ada response yang cukup.
- `open|filtered`: Nmap tidak bisa membedakan open dan filtered.
- `closed|filtered`: Nmap tidak bisa membedakan closed dan filtered.

**Command umum**

```bash
nmap 192.168.1.10
nmap -sV -p 22,80,443 192.168.1.10
nmap -Pn -p- 192.168.1.10
nmap -sV --script default,safe -oA scan-web 192.168.1.10
nmap -sn 192.168.1.0/24
nmap --top-ports 100 --reason 192.168.1.0/24
nmap -sV --version-light -p 443 example.com
```

**Catatan sysadmin/security**

Scan hanya sistem yang kamu miliki atau punya izin eksplisit. `-p-` melakukan scan semua TCP port dan bisa noisy. Untuk lingkungan produksi, kontrol timing dan scope agar tidak mengganggu service atau memicu alert tanpa koordinasi.

**Workflow audit exposure**

```bash
nmap -sn 10.10.10.0/24
nmap --top-ports 100 -oA discovery-top100 10.10.10.0/24
nmap -sV -p 22,80,443,8080 -oA service-check 10.10.10.10
ss -tulpn
sudo firewall-cmd --list-all
```

Bandingkan hasil external scan dengan local listener (`ss`) dan firewall rules. Jika `ss` menunjukkan service listen tetapi Nmap dari luar filtered, kemungkinan firewall atau network path memblokir.

**Common mistakes**

- scan tanpa izin atau tanpa scope tertulis
- menganggap `filtered` berarti host down
- memakai `-Pn` ke network besar tanpa alasan
- menjalankan NSE script agresif di production tanpa koordinasi
- tidak menyimpan output dengan `-oA` untuk audit trail
