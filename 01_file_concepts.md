# File Concepts

## Ringkasan

Cakupan: konsep file pada Linux.

Cakupan utama:

- metadata file dan inode
- file type
- symbolic link dan hard link
- file descriptor dan standard streams
- device files dan virtual filesystem
- FHS dan `usrmerge`

## Apa Itu File

Secara sederhana, file adalah objek yang dipakai sistem operasi untuk menyimpan atau menyajikan data.

Data itu bisa berupa:

- dokumen teks
- binary program
- konfigurasi
- representasi perangkat
- stream komunikasi

Di Linux, file tidak selalu berarti "berkas biasa" seperti `notes.txt`. Direktori, device, dan socket juga memiliki representasi file.

## Metadata File dan Inode

Saat kita berbicara tentang file di Linux, yang penting bukan hanya isi file, tetapi juga metadata-nya.

Metadata umum meliputi:

- ukuran file
- owner
- group
- permissions
- timestamps
- link count
- lokasi blok data di storage

Pada banyak filesystem Linux, metadata penting ini disimpan dalam struktur bernama inode.

**Apa Itu Inode**

Inode adalah struktur data yang menyimpan informasi tentang file, tetapi biasanya tidak menyimpan nama file itu sendiri.

Secara konseptual:

- nama file disimpan di direktori
- metadata file disimpan di inode
- isi file disimpan di blok data

Artinya, nama file dan isi file tidak terikat secara sederhana seperti yang sering dibayangkan pemula.

**Informasi yang Umumnya Ada di Inode**

- file type
- permission bits
- UID owner
- GID group
- ukuran file
- timestamp akses, modifikasi, dan perubahan metadata
- jumlah hard link
- pointer ke blok data

**Melihat Inode**

Menampilkan inode number:

```bash
ls -li
```

Melihat metadata lebih detail:

```bash
stat nama-file
```

Contoh interpretasi penting:

- jika dua nama file punya inode yang sama, kemungkinan itu hard link
- jika inode berbeda, berarti itu objek file yang berbeda

## Jenis File di Linux

Linux mengenal beberapa file type utama. Ini biasanya terlihat pada karakter pertama output `ls -l`.

| Tipe | Simbol | Arti |
| --- | --- | --- |
| Regular file | `-` | File biasa seperti teks, binary, gambar |
| Directory | `d` | Wadah untuk nama file dan entry direktori |
| Symbolic link | `l` | Link yang menunjuk ke path lain |
| Character device | `c` | Device yang beroperasi byte per byte |
| Block device | `b` | Device yang beroperasi per blok |
| Named pipe | `p` | Kanal komunikasi antar process |
| Socket | `s` | Endpoint komunikasi lokal antar process, misalnya Unix domain socket |

Catatan: socket yang muncul sebagai entry filesystem biasanya adalah Unix domain socket lokal. Network socket TCP/UDP lebih sering dilihat dengan tool seperti `ss`, bukan sebagai file biasa di directory tree.

**Regular File**

Ini adalah file yang paling familiar:

- `.txt`
- `.conf`
- binary executable
- script

Contoh:

```bash
file /bin/ls
file /etc/hosts
```

Command `file` berguna untuk mengenali jenis isi file, bukan hanya ekstensi namanya.

**Directory**

Direktori bukan sekadar "folder visual". Di Linux, direktori adalah file khusus yang menyimpan mapping antara:

- nama file
- inode

Itulah sebabnya permission direktori punya arti berbeda dari permission regular file.

**Symbolic Link**

Symbolic link atau symlink adalah file khusus yang menyimpan path ke target lain.

Membuat symlink:

```bash
ln -s target linkname
```

Contoh:

```bash
ln -s /var/log log-link
```

Karakteristik symlink:

- menunjuk ke path, bukan langsung ke inode target
- bisa menunjuk lintas filesystem
- bisa menjadi broken link jika target hilang

Melihat symlink:

```bash
ls -l
```

Output biasanya tampak seperti:

```text
log-link -> /var/log
```

**Hard Link**

Hard link adalah nama tambahan yang menunjuk ke inode yang sama.

Membuat hard link:

```bash
ln target hardlink-name
```

Karakteristik hard link:

- menunjuk ke inode yang sama
- isi file tetap bisa diakses selama masih ada minimal satu hard link
- umumnya tidak dipakai untuk direktori biasa
- biasanya tidak bisa lintas filesystem

Contoh cara membedakan:

```bash
ls -li
```

Jika dua nama file memiliki inode number yang sama, itu hard link ke file yang sama.

**Symlink vs Hard Link**

| Aspek | Symlink | Hard Link |
| --- | --- | --- |
| Menunjuk ke | Path target | Inode target |
| Bisa lintas filesystem | Ya | Umumnya tidak |
| Bisa menunjuk ke direktori | Ya | Umumnya tidak |
| Rusak jika target dihapus | Ya | Tidak, selama masih ada link lain |
| Inode sama dengan target | Tidak | Ya |

## File Descriptors dan Standard Streams

Saat process bekerja dengan file, Linux biasanya memakai file descriptor.

Standard streams yang sangat penting:

| Stream | FD | Fungsi |
| --- | --- | --- |
| stdin | `0` | Input standar |
| stdout | `1` | Output standar |
| stderr | `2` | Output error |

Representasi path yang umum:

- `/dev/stdin`
- `/dev/stdout`
- `/dev/stderr`

Contoh:

```bash
echo "halo" > /dev/stdout
echo "error message" > /dev/stderr
```

Topik ini penting karena redirection, pipe, dan logging sangat bergantung pada pemahaman standard streams.

## Buffered vs Unbuffered I/O

**Unbuffered I/O**

Pada unbuffered I/O, operasi baca atau tulis lebih dekat ke interaksi langsung dengan kernel atau device tanpa buffer besar di level aplikasi.

Karakteristik:

- respons lebih langsung
- cocok untuk kondisi tertentu yang butuh kontrol lebih ketat
- kurang efisien untuk volume data besar jika dilakukan byte per byte

Contoh use case:

- komunikasi device tertentu
- serial communication
- workload real-time tertentu

**Buffered I/O**

Pada buffered I/O, data ditampung dulu dalam buffer di memory sebelum diproses lebih lanjut.

Untuk write:

- program menulis ke buffer
- buffer di-flush ke storage atau device saat diperlukan

Untuk read:

- sistem mengambil blok data lebih besar
- program membaca dari buffer itu

Keuntungan buffered I/O:

- lebih efisien
- mengurangi jumlah operasi langsung ke hardware
- performa umumnya lebih baik untuk file biasa

Konsekuensinya:

- ada jeda antara write logis dan write fisik
- data dapat belum benar-benar persisten sebelum flush atau sync

**Kenapa Ini Penting untuk Admin**

Konsep buffering penting saat memahami:

- kenapa log belum langsung muncul
- kenapa data bisa hilang saat crash
- kenapa `sync` atau flush penting pada kondisi tertentu

## Device Files dan Filosofi "Everything Is a File"

Salah satu filosofi Unix/Linux yang paling terkenal adalah:

```text
everything is a file
```

Artinya, banyak resource sistem diakses dengan pola yang mirip:

- `open`
- `read`
- `write`
- `close`

Perangkat keras dan perangkat virtual direpresentasikan lewat device files, biasanya di bawah `/dev`.

## Character Devices

Character device mentransfer data sebagai aliran byte.

Contoh:

- keyboard
- terminal
- serial port

Ciri umum:

- data diproses secara sekuensial
- sering diasosiasikan dengan stream

Contoh device:

```text
/dev/tty
```

## Block Devices

Block device mentransfer data dalam blok.

Contoh:

- HDD
- SSD
- USB storage

Ciri umum:

- efisien untuk storage
- mendukung random access
- sangat penting untuk filesystem dan partitioning

Contoh device:

```text
/dev/sda
/dev/nvme0n1
```

## Pseudo Devices

Pseudo devices tidak mewakili hardware fisik langsung, tetapi disediakan kernel agar process bisa berinteraksi dengan fungsi tertentu melalui interface file.

**`/dev/null`**

Sering disebut black hole device.

Karakteristik:

- apa pun yang ditulis ke sini akan dibuang
- membaca dari sini langsung menghasilkan EOF

Contoh:

```bash
command > /dev/null 2>&1
```

Artinya:

- stdout dibuang ke `/dev/null`
- stderr diarahkan ke lokasi yang sama

**`/dev/zero`**

Saat dibaca, device ini menghasilkan byte `0x00` tanpa akhir.

Use case umum:

- membuat file uji
- menginisialisasi area tertentu

Contoh:

```bash
dd if=/dev/zero of=file.img bs=1M count=100
```

**`/dev/random` dan `/dev/urandom`**

Keduanya menyediakan random bytes dari kernel.

Perbedaan tradisional:

- `/dev/random` dapat blocking jika entropy dianggap kurang
- `/dev/urandom` non-blocking dan menjadi pilihan umum modern

Use case:

- session token
- UUID
- key material
- cryptographic operations

Pada Linux modern, `/dev/urandom` dianggap aman untuk hampir semua kebutuhan umum kriptografi.

**`/dev/loop`**

Loop device memungkinkan file biasa diperlakukan seolah-olah block device.

Ini berguna misalnya untuk:

- mount file image
- testing filesystem
- image-based workflow

## Virtual Filesystems

Beberapa filesystem di Linux tidak benar-benar menyimpan data seperti disk biasa. Mereka menyajikan data yang dibuat kernel secara dinamis.

Dua yang paling penting untuk admin dasar:

- `/proc`
- `/sys`

## `/proc`

`/proc` adalah virtual filesystem yang menampilkan informasi tentang:

- kernel
- hardware
- proses yang sedang berjalan
- status sistem

Isi `procfs` tidak dibaca dari disk biasa, tetapi dibangkitkan saat diakses.

### File Penting di `/proc`

#### `/proc/cpuinfo`

Menampilkan informasi CPU:

- vendor
- model
- flags
- jumlah logical CPU

Contoh:

```bash
cat /proc/cpuinfo
```

#### `/proc/meminfo`

Menampilkan informasi memory:

- total RAM
- free memory
- buffers
- cache
- swap

Contoh:

```bash
cat /proc/meminfo
```

#### `/proc/version`

Menampilkan versi kernel dan informasi build.

```bash
cat /proc/version
```

#### `/proc/uptime`

Menampilkan:

- total uptime
- total idle time

```bash
cat /proc/uptime
```

#### `/proc/loadavg`

Menampilkan:

- load average 1 menit
- load average 5 menit
- load average 15 menit
- informasi process

```bash
cat /proc/loadavg
```

### `/proc/<PID>`

Setiap process biasanya punya direktori sendiri.

Contoh:

```text
/proc/1
/proc/2500
```

Informasi yang bisa ditemukan:

- command line
- environment
- open file descriptors
- memory map
- status process

Ini sangat berguna untuk troubleshooting process.

## `/sys`

`/sys` atau `sysfs` menampilkan informasi tentang:

- devices
- drivers
- kernel subsystems
- state hardware tertentu

Admin sering menemui `/sys` saat berurusan dengan:

- disk
- network interface
- power management
- tuning kernel atau device tertentu

## Filesystem Hierarchy Standard

FHS atau Filesystem Hierarchy Standard adalah pedoman struktur direktori pada sistem Unix-like dan Linux.

Tujuannya:

- membuat layout filesystem konsisten
- mempermudah admin mencari file
- memudahkan software berjalan lintas distribusi

## Direktori Penting dalam FHS

**`/`**

Root directory adalah puncak dari seluruh filesystem hierarchy.

Semua path absolut dimulai dari sini.

Contoh:

```text
/etc/hosts
/var/log
/home/narendra
```

**`/bin`**

Secara historis berisi binary penting untuk penggunaan dasar dan boot/recovery.

Contoh:

- `ls`
- `cp`
- `mv`
- `cat`

Pada banyak distro modern, `/bin` sudah di-merge ke `/usr/bin`.

**`/boot`**

Berisi file yang dibutuhkan untuk boot:

- kernel
- initramfs atau initrd
- file bootloader

**`/dev`**

Berisi device files:

- hardware device
- pseudo device
- terminal device

Contoh:

- `/dev/null`
- `/dev/sda`
- `/dev/tty`

**`/etc`**

Berisi konfigurasi sistem global.

Contoh:

- `/etc/passwd`
- `/etc/hosts`
- `/etc/ssh/sshd_config`

Prinsip penting:

- ini biasanya berisi config, bukan binary
- banyak file di sini penting untuk backup dan audit perubahan

**`/home`**

Berisi home directory user biasa.

Contoh:

```text
/home/narendra
```

Di dalamnya biasanya ada:

- dokumen user
- shell config
- file pribadi

**`/lib`, `/lib64`**

Secara historis berisi:

- shared libraries untuk binary penting
- kernel modules

Pada sistem modern, banyak distro juga telah menggabungkannya ke `/usr/lib` atau `/usr/lib64`.

**`/media`**

Mount point untuk removable media yang biasanya dikelola otomatis oleh desktop environment.

Contoh:

- USB drive
- CD atau DVD

**`/mnt`**

Mount point sementara yang sering dipakai admin untuk mount manual.

Contoh:

```bash
mount /dev/sdb1 /mnt
```

**`/opt`**

Dipakai untuk software tambahan atau third-party software yang tidak mengikuti layout package distro utama.

Contoh:

- `/opt/google`
- `/opt/vendor-app`

**`/proc`**

Virtual filesystem untuk informasi kernel dan process.

**`/root`**

Home directory milik user `root`.

Ini berbeda dari `/`, yang merupakan root directory filesystem.

**`/run`**

Berisi runtime data sejak sistem boot.

Contoh:

- PID files
- sockets
- lock files

Data di sini umumnya tidak persisten setelah reboot.

**`/sbin`**

Secara historis berisi binary administrasi sistem.

Contoh:

- `fsck`
- `reboot`
- utility admin lainnya

Pada sistem modern, sering di-merge ke `/usr/sbin`.

**`/srv`**

Berisi data untuk service yang disajikan sistem.

Contoh:

- `/srv/ftp`
- `/srv/www`

**`/sys`**

Virtual filesystem untuk informasi device dan kernel subsystems.

**`/tmp`**

Berisi file sementara.

Karakteristik:

- dipakai aplikasi dan user
- banyak sistem membersihkannya secara berkala
- tidak cocok untuk menyimpan data penting jangka panjang

**`/usr`**

Berisi data yang relatif shareable dan lebih statis:

- binary userland
- library
- dokumentasi
- data aplikasi

Subdirektori yang sering ditemui:

- `/usr/bin`
- `/usr/lib`
- `/usr/share`

**`/usr/local`**

Dipakai untuk software yang diinstal manual oleh administrator.

Prinsip penting:

- biasanya tidak dikelola package manager distro
- cocok untuk local custom installs

**`/var`**

Berisi data yang sering berubah.

Contoh:

- `/var/log`
- `/var/cache`
- `/var/spool`
- `/var/lib`
- `/var/www`

Ini salah satu direktori paling penting untuk troubleshooting karena banyak state sistem dan aplikasi berubah di sini.

## usrmerge

**Apa Itu usrmerge**

`usrmerge` adalah pendekatan modern untuk menyederhanakan layout filesystem Linux dengan menggabungkan direktori historis di root ke pasangan mereka di bawah `/usr`.

Contoh umum:

```text
/bin   -> /usr/bin
/sbin  -> /usr/sbin
/lib   -> /usr/lib
/lib64 -> /usr/lib64
```

Pada sistem yang sudah menerapkan ini, direktori lama sering menjadi symlink.

### Kenapa Dulu Dipisah

Pada sistem lama:

- `/usr` bisa berada di partition terpisah
- bahkan bisa tersedia lewat network
- sistem tetap butuh binary penting sebelum `/usr` siap

Karena itu direktori seperti `/bin`, `/sbin`, dan `/lib` harus tersedia langsung di root filesystem.

### Kenapa Sekarang Banyak Sistem Menggabungkannya

Pada sistem modern:

- boot process lebih fleksibel
- initramfs membantu menyiapkan sistem lebih awal
- separate `/usr` jauh lebih jarang

Hasilnya:

- layout lebih sederhana
- duplikasi berkurang
- package management dan maintenance lebih konsisten

## Command Penting untuk Memahami File Concepts

```bash
ls -l
ls -li
stat file.txt
file file.txt
readlink linkname
find /path -type f
find /path -type l
cat /proc/cpuinfo
cat /proc/meminfo
mount
findmnt
```

## Common Mistakes

- mengira semua "file" di Linux adalah regular file
- mencampur root directory `/` dengan root home directory `/root`
- tidak membedakan symlink dan hard link
- menganggap `/proc` dan `/sys` menyimpan data biasa di disk
- menghapus atau memindahkan file di `/etc`, `/dev`, atau `/var` tanpa memahami dampaknya

## Ringkasan Command

```bash
ls -l
ls -li
stat file.txt
file file.txt
readlink linkname
find /path -type f
find /path -type l
cat /proc/cpuinfo
cat /proc/meminfo
mount
findmnt
```
