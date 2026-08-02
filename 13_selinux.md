# SELinux

## Ringkasan

Cakupan: Security-Enhanced Linux atau `SELinux` pada Linux.

Cakupan utama:

- `DAC` dan `MAC`
- mode `SELinux`
- context file dan process
- labeling
- booleans
- port management
- troubleshooting dan auditing

## Konsep

`SELinux` adalah mandatory access control framework pada kernel Linux.

Tujuan utama:

- membatasi akses process ke resource
- mengurangi dampak compromise
- menerapkan policy yang lebih ketat daripada permission UNIX biasa

## `DAC` vs `MAC`

### `DAC`

`DAC` atau Discretionary Access Control adalah model permission standar Linux berdasarkan:

- owner
- group
- mode bits

Contoh:

- `chmod`
- `chown`

Kelemahan utama:

- jika process berjalan sebagai `root`, akses biasanya sangat luas

**`MAC`**

`MAC` atau Mandatory Access Control menerapkan policy yang ditentukan sistem.

Pada model ini:

- akses tidak hanya ditentukan owner dan mode bits
- process `root` tetap bisa dibatasi oleh policy

## Mode `SELinux`

Lihat mode saat ini:

```bash
getenforce
sestatus
```

Mode utama:

| Mode | Arti |
| --- | --- |
| `Enforcing` | policy diterapkan |
| `Permissive` | pelanggaran dicatat, tetapi tidak diblokir |
| `Disabled` | `SELinux` tidak aktif |

### Ubah Mode Sementara

```bash
sudo setenforce 0
sudo setenforce 1
```

Arti:

- `0` untuk `Permissive`
- `1` untuk `Enforcing`

### Konfigurasi Persisten

File umum:

```text
/etc/selinux/config
```

Contoh:

```text
SELINUX=enforcing
SELINUXTYPE=targeted
```

## Policy Type

Policy type umum:

- `targeted`
- `mls`

Pada kebanyakan sistem enterprise Linux, policy default yang umum adalah:

```text
targeted
```

Artinya:

- process tertentu dibatasi secara ketat
- banyak user space biasa tetap berada di domain yang lebih longgar

## Security Context

`SELinux` menggunakan security context untuk file dan process.

Contoh context:

```text
system_u:object_r:httpd_sys_content_t:s0
```

Komponen umum:

- user
- role
- type
- level

Bagian yang paling sering diperhatikan saat administrasi sehari-hari adalah `type`.

## File Context

Lihat context file:

```bash
ls -Z
ls -lZ /var/www/html
```

Contoh type file:

- `httpd_sys_content_t`
- `user_home_t`
- `ssh_home_t`

Jika type file salah, service dapat gagal walaupun permission UNIX terlihat benar.

## Process Context

Lihat context process:

```bash
ps -eZ
ps -efZ
```

Contoh type process:

- `httpd_t`
- `sshd_t`
- `init_t`

Policy `SELinux` umumnya memutuskan apakah domain process tertentu boleh mengakses type file atau port tertentu.

## Labeling

**`chcon`**

Ubah context file secara langsung:

```bash
sudo chcon -t httpd_sys_content_t /var/www/html/index.html
sudo chcon -R -t httpd_sys_content_t /var/www/html
```

Catatan:

- berguna untuk testing atau perubahan cepat
- tidak selalu persisten terhadap relabel

**`restorecon`**

Kembalikan context sesuai policy default:

```bash
sudo restorecon -v /var/www/html/index.html
sudo restorecon -Rv /var/www/html
```

Use case:

- file hasil copy memiliki label salah
- perlu mengembalikan label sesuai rule default

**`semanage fcontext`**

Untuk perubahan persistennya, gunakan mapping context:

```bash
sudo semanage fcontext -a -t httpd_sys_content_t '/public(/.*)?'
sudo restorecon -Rv /public
```

Lihat mapping:

```bash
semanage fcontext -l
```

## Boolean

Boolean dipakai untuk mengaktifkan atau menonaktifkan perilaku policy tertentu.

Lihat boolean:

```bash
getsebool -a
semanage boolean -l
```

Contoh:

```bash
getsebool httpd_can_network_connect
sudo setsebool httpd_can_network_connect on
sudo setsebool -P httpd_can_network_connect on
```

Catatan:

- tanpa `-P`, perubahan biasanya tidak persisten
- gunakan boolean sebelum membuat policy kustom jika memang boolean resmi sudah tersedia

## Port Management

`SELinux` juga membatasi port yang boleh dipakai oleh domain tertentu.

Lihat daftar port:

```bash
semanage port -l
```

Contoh tambah port untuk web service:

```bash
sudo semanage port -a -t http_port_t -p tcp 8080
```

Jika port sudah ada dan ingin diubah:

```bash
sudo semanage port -m -t http_port_t -p tcp 8080
```

Hapus mapping:

```bash
sudo semanage port -d -t http_port_t -p tcp 8080
```

## Audit dan Log

`SELinux` mencatat denial di log audit.

Command yang sering dipakai:

```bash
ausearch -m avc -ts recent
journalctl -t setroubleshoot
```

Jika tersedia, `sealert` bisa membantu memberi penjelasan:

```bash
sealert -a /var/log/audit/audit.log
```

## `audit2allow`

`audit2allow` dapat mengubah denial log menjadi saran rule policy.

Contoh:

```bash
ausearch -m avc -ts recent | audit2allow
```

Gunakan hati-hati.

Prinsip:

- pahami penyebab denial dulu
- jangan langsung menerima semua rule hasil `audit2allow`
- cek apakah masalah sebenarnya hanya label file, boolean, atau port

## Workflow Troubleshooting

Urutan kerja yang umum:

1. cek mode `SELinux`
2. cek context file
3. cek context process
4. cek boolean terkait
5. cek port mapping
6. cek log denial
7. terapkan fix yang paling sempit

## Troubleshooting

### Service Jalan, Tetapi Tidak Bisa Akses File

Cek:

```bash
ls -lZ /path/to/file
ps -efZ | grep process-name
```

Curigai:

- file type salah
- process domain tidak diizinkan ke file type tersebut

### Website Gagal Setelah Copy File Manual

Workflow umum:

```bash
ls -lZ /var/www/html
sudo restorecon -Rv /var/www/html
```

Masalah umum:

- file disalin dari home directory
- file mewarisi label yang tidak cocok untuk web server

### Service Tidak Bisa Bind ke Port Baru

Cek:

```bash
semanage port -l | grep http_port_t
```

Jika perlu:

```bash
sudo semanage port -a -t http_port_t -p tcp 8080
```

### Perlu Membuka Akses Network untuk `httpd`

Cek boolean:

```bash
getsebool httpd_can_network_connect
sudo setsebool -P httpd_can_network_connect on
```

### Menguji Apakah Denial Berasal dari `SELinux`

Langkah uji cepat:

```bash
getenforce
sudo setenforce 0
```

Jika masalah hilang di `Permissive`, kemungkinan ada policy issue.

Setelah uji:

```bash
sudo setenforce 1
```

Jangan meninggalkan sistem production dalam `Permissive` tanpa alasan jelas.

## Common Mistakes

- langsung menonaktifkan `SELinux`
- memakai `chcon` untuk perubahan yang seharusnya persisten
- lupa `restorecon` setelah menambah rule `fcontext`
- mengabaikan port policy
- menjalankan `audit2allow` tanpa analisis

## Command

```bash
getenforce
sestatus
sudo setenforce 0
sudo setenforce 1
ls -Z
ls -lZ /var/www/html
ps -efZ
sudo chcon -R -t httpd_sys_content_t /var/www/html
sudo restorecon -Rv /var/www/html
semanage fcontext -l
sudo semanage fcontext -a -t httpd_sys_content_t '/public(/.*)?'
getsebool -a
sudo setsebool -P httpd_can_network_connect on
semanage port -l
sudo semanage port -a -t http_port_t -p tcp 8080
ausearch -m avc -ts recent
```

## Operational Notes

**Label dan policy**

SELinux bekerja dengan label dan policy. Process berjalan dalam domain/type tertentu, file punya type tertentu, dan policy menentukan domain mana boleh melakukan aksi apa terhadap type mana.

Karena itu problem SELinux sering terlihat seperti permission error biasa, padahal `ls -l` tampak benar. Cek context dengan:

```bash
ls -Z /path
ps -eZ | grep nama-service
```

**Mode**

- `Enforcing`: policy diterapkan; akses yang tidak diizinkan ditolak.
- `Permissive`: policy tidak menolak akses, tetapi denial tetap dicatat.
- `Disabled`: SELinux tidak aktif.

Gunakan permissive sementara hanya untuk membuktikan sumber masalah. Jangan menjadikan `Disabled` sebagai solusi default.

**`chcon` vs `semanage fcontext`**

- `chcon`: mengubah context langsung pada file, tetapi bisa hilang saat relabel/restorecon.
- `semanage fcontext`: membuat mapping permanen path ke context.
- `restorecon`: menerapkan context sesuai policy dan mapping permanen.

Workflow yang lebih aman untuk path custom:

```bash
sudo semanage fcontext -a -t httpd_sys_content_t '/srv/www(/.*)?'
sudo restorecon -Rv /srv/www
```

**Membaca AVC denial**

AVC denial biasanya memberi informasi:

- source context
- target context
- object class
- permission yang diminta
- process atau command terkait

Pertanyaan yang harus dijawab:

- domain process apa yang meminta akses?
- target object type apa?
- permission apa yang diminta?
- apakah path label salah?
- apakah ada boolean resmi untuk use case itu?
- apakah port type belum didaftarkan?

**Workflow praktis**

```bash
getenforce
ls -Z /path
ps -eZ | grep nama-service
ausearch -m AVC -ts recent
sealert -a /var/log/audit/audit.log
```

Jika masalah hilang saat permissive tetapi muncul saat enforcing, besar kemungkinan SELinux terlibat. Tetap cari akar masalahnya, jangan langsung generate policy custom.
