# Backup, RAID, and Encryption

## Tujuan Belajar

Cakupan: backup/restore strategy, RAID dengan Linux MD, LUKS disk encryption, dan WireGuard untuk secure network tunnel.

List pembahasan:

- backup vs snapshot vs replication
- restore test
- RAID level dan failure mode
- LUKS header dan key management
- WireGuard interface, peers, allowed IPs, dan keepalive

## Backup Strategy

Backup adalah salinan data yang bisa dipakai untuk restore saat data utama rusak, hilang, terenkripsi ransomware, atau salah hapus.

Backup yang baik menjawab:

- data apa yang dibackup?
- seberapa sering backup dibuat?
- berapa lama backup disimpan?
- di mana backup disimpan?
- siapa yang bisa membaca backup?
- apakah backup terenkripsi?
- kapan terakhir restore test berhasil?

Pola umum:

- full backup: semua data.
- incremental backup: perubahan sejak backup terakhir.
- differential backup: perubahan sejak full backup terakhir.
- snapshot: point-in-time view pada storage/filesystem tertentu.
- replication: menyalin perubahan ke sistem lain.

Snapshot dan replication bukan pengganti backup jika attacker, bug, atau operator error ikut tersalin ke replica.

## Restore Test

Backup belum terbukti sampai restore berhasil.

Minimal restore test:

```bash
mkdir /tmp/restore-test
tar -xzf backup.tar.gz -C /tmp/restore-test
find /tmp/restore-test -type f | head
```

Untuk service penting:

- restore file
- restore permission/owner
- restore ACL/SELinux context bila relevan
- restore database dengan prosedur resmi
- jalankan service di environment test
- catat waktu restore

## Metadata Backup

Data saja tidak cukup. Metadata sering penting:

- owner dan group
- permission
- ACL
- SELinux context
- extended attributes
- symlink dan hard link
- sparse file

Tool seperti `rsync -aAX` atau `tar` dengan opsi xattrs/ACL bisa diperlukan tergantung distro dan filesystem.

## RAID

RAID menggabungkan beberapa disk menjadi logical device. RAID dapat meningkatkan availability atau performance, tetapi bukan backup.

Level umum:

- RAID 0: striping, performance, tidak ada redundancy.
- RAID 1: mirroring, redundancy sederhana.
- RAID 5: parity tunggal, tahan satu disk gagal, rebuild bisa berat.
- RAID 6: parity ganda, tahan dua disk gagal.
- RAID 10: mirror + stripe, performa dan redundancy baik, butuh lebih banyak disk.

Linux software RAID memakai MD subsystem dan biasanya dikelola dengan `mdadm`.

Command umum:

```bash
cat /proc/mdstat
sudo mdadm --detail /dev/md0
sudo mdadm --assemble --scan
```

Saat degraded array:

- jangan panik dan jangan reboot sembarangan
- catat status array
- cek disk mana yang failed
- cek log kernel
- pastikan backup terbaru
- ganti disk sesuai prosedur

Kernel documentation mencatat bahwa dirty + degraded RAID5/RAID6 bisa berisiko data corruption karena parity tidak dapat dipercaya.

## LUKS

LUKS adalah format disk encryption yang umum dipakai di Linux melalui `cryptsetup`. LUKS menyimpan metadata/header di awal device dan mendukung beberapa key slot untuk membuka volume key.

Command umum:

```bash
sudo cryptsetup luksFormat /dev/sdb1
sudo cryptsetup open /dev/sdb1 secure_data
sudo mkfs.ext4 /dev/mapper/secure_data
sudo mount /dev/mapper/secure_data /mnt/secure
sudo umount /mnt/secure
sudo cryptsetup close secure_data
```

Header backup sangat penting:

```bash
sudo cryptsetup luksHeaderBackup --header-backup-file luks-header.img /dev/sdb1
```

Jika LUKS header rusak dan tidak ada backup header, data bisa tidak bisa dipulihkan walau passphrase benar.

## Encryption Notes

Encryption melindungi data at rest jika disk hilang atau host mati. Encryption tidak otomatis melindungi data saat filesystem sudah unlocked dan service berjalan.

Yang tetap perlu dijaga:

- passphrase
- key file
- header backup
- memory exposure saat volume terbuka
- backup encryption
- recovery procedure

## WireGuard

WireGuard adalah secure network tunnel berbasis cryptographic keys. Di Linux, interface WireGuard dapat dibuat sebagai network interface seperti `wg0`.

Konsep penting:

- private key: disimpan rahasia di host.
- public key: dibagikan ke peer.
- peer: endpoint WireGuard lain.
- allowed IPs: menentukan traffic apa yang diarahkan ke peer dan IP apa yang diterima dari peer.
- endpoint: alamat IP/hostname dan port peer remote.
- persistent keepalive: berguna untuk peer di balik NAT tertentu.

Command dasar:

```bash
sudo ip link add dev wg0 type wireguard
sudo ip address add dev wg0 10.0.0.1/24
sudo wg setconf wg0 /etc/wireguard/wg0.conf
sudo ip link set wg0 up
sudo wg show
```

Catatan: `wg setconf` memakai format konfigurasi low-level untuk `wg`. Jika file `wg0.conf` memakai format `wg-quick` seperti `Address`, `DNS`, atau `PostUp`, gunakan `sudo wg-quick up wg0`.

Allowed IPs harus dipahami hati-hati. `0.0.0.0/0` berarti default route IPv4 bisa diarahkan lewat tunnel jika routing policy mendukung.

## Common Mistakes

- menganggap RAID sebagai backup
- tidak pernah melakukan restore test
- backup tidak mencakup permission/ACL/context
- menyimpan backup di host yang sama tanpa isolasi
- tidak membuat LUKS header backup
- kehilangan key/passphrase encryption
- salah memahami WireGuard `AllowedIPs`
- membuka tunnel tanpa firewall dan routing policy yang jelas

## Referensi

- Linux kernel MD/RAID documentation: https://www.kernel.org/doc/html/latest/admin-guide/md.html
- cryptsetup/LUKS FAQ: https://gitlab.com/cryptsetup/cryptsetup/-/blob/main/FAQ.md
- cryptsetup project documentation: https://gitlab.com/cryptsetup/cryptsetup/blob/master/README.md
- WireGuard Quick Start: https://www.wireguard.com/quickstart/
- Docker volume backup/restore concepts: https://docs.docker.com/engine/storage/volumes/
