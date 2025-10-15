# Linux Directory Structure

## /

Root directory, direktori paling atas dalam sistem file Linux.


## /bin

Berisi **command binaries** yang digunakan oleh semua user.  
Contoh: ls, cat, cp

> Saat ini banyak sistem modern meletakkannya di **/usr/bin**.


## /boot

Berisi **file-file bootloader** yang dibutuhkan untuk proses booting.

## /dev

Berisi **device files** yang merepresentasikan hardware maupun pseudo devices.

Contoh: /dev/null, /dev/sda, /dev/tty

## /etc

Berisi **file dan direktori konfigurasi sistem**.

Contoh: /etc/passwd, /etc/hosts

## /home

Berisi **personal directory untuk setiap user**.

Contoh: /home/naren

## /lib

Berisi **library files** yang mendukung binaries di /bin dan /sbin.

> Pada sistem modern, digantikan oleh **/usr/lib**.

## /media

Berisi **mount point untuk removable storage** (seperti USB, CD-ROM).

## /mnt

Berisi **mount point sementara** untuk filesystem tambahan.

## /opt

Berisi **optional software packages** atau aplikasi tambahan.

## /proc

Berisi **virtual filesystem** yang berisi informasi runtime tentang sistem dan proses.

Contoh: /proc/cpuinfo, /proc/meminfo

## /root

Berisi **personal data untuk root user**.

## /run

Berisi **run-time data**.

File di sini akan dihapus atau dikosongkan saat sistem reboot atau shutdown.

## /sbin

Berisi **essential system binaries** yang biasanya digunakan oleh root user.

Contoh: fsck, reboot, ifconfig

## /srv

Berisi **file untuk services**, misalnya web atau FTP, jika tidak disimpan di /var.

## /sys

Berisi **informasi tentang devices, drivers, dan fitur kernel** (virtual filesystem).

## /tmp

Berisi **temporary files** yang dibuat oleh sistem atau user.

> Biasanya dihapus setiap kali sistem reboot.

## /usr

Berisi **shareable dan read-only data** seperti aplikasi dan library.

Subdirektori penting:

- /usr/bin — user commands

- /usr/lib — libraries

- /usr/local — instalasi manual dari user

## /var

Berisi **data yang berubah-ubah (variable data)** seperti logs, databases, websites, dan email.

## /lost+found

Berisi **file recovery** hasil pemeriksaan sistem file (fsck) setelah crash.
