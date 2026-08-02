# Filesystems, Mounts, and Storage

## Ringkasan

Cakupan: filesystem, mounting, mount options, `fstab`, dan storage access pada Linux.

Cakupan utama:

- block device, partition, filesystem, dan mount point
- command inspeksi storage
- mount dan unmount
- mount options
- `fstab`
- remote filesystem dan removable media
- troubleshooting filesystem dasar

## Konsep

Urutan konsep storage yang umum:

```text
disk -> partition -> filesystem -> mount point
```

Istilah penting:

- disk: device fisik atau virtual
- partition: pembagian logical pada disk
- filesystem: format data pada partition
- mount point: direktori tempat filesystem diakses

## Device dan Partition

Lihat device:

```bash
lsblk
blkid
fdisk -l
```

Contoh device:

- `/dev/sda`
- `/dev/sda1`
- `/dev/nvme0n1`
- `/dev/nvme0n1p1`

## Filesystem

Filesystem umum pada Linux:

- `ext4`
- `xfs`
- `btrfs`
- `vfat`
- `exfat`

Lihat filesystem:

```bash
lsblk -f
blkid
```

## Mount

Mount membuat filesystem tersedia pada direktori tertentu.

Contoh:

```bash
sudo mount /dev/sdb1 /mnt/data
```

Verifikasi:

```bash
mount
findmnt
df -h
```

## Unmount

Unmount melepaskan filesystem dari mount point.

```bash
sudo umount /mnt/data
sudo umount /dev/sdb1
```

Jika `umount` gagal, curigai:

- shell masih berada di mount point
- ada process yang masih memakai filesystem

Lihat process yang memakai mount:

```bash
lsof +D /mnt/data
fuser -vm /mnt/data
```

## Membuat Filesystem

Contoh:

```bash
sudo mkfs.ext4 /dev/sdb1
sudo mkfs.xfs /dev/sdb1
```

Catatan:

- `mkfs` menghapus isi lama pada target
- verifikasi device dengan sangat hati-hati sebelum menjalankan

## Mount Options

Mount options memengaruhi perilaku filesystem.

Contoh:

```bash
sudo mount -o ro /dev/sdb1 /mnt/data
sudo mount -o noexec,nosuid,nodev /dev/sdb1 /mnt/data
```

Options umum:

| Option | Fungsi |
| --- | --- |
| `ro` | read-only |
| `rw` | read-write |
| `noexec` | blokir eksekusi binary |
| `nosuid` | abaikan SUID dan SGID |
| `nodev` | abaikan device file pada mount |
| `noatime` | kurangi update access time |
| `defaults` | opsi default filesystem |

Use case umum:

- `ro` untuk mount aman saat investigasi
- `noexec,nosuid,nodev` untuk hardening mount tertentu

## Bind Mount

Bind mount membuat direktori terlihat di path lain.

```bash
sudo mount --bind /data /var/www/data
```

Use case:

- menyajikan path yang sama ke lokasi berbeda
- reorganisasi layout storage tanpa memindahkan data

## `fstab`

File:

```text
/etc/fstab
```

Fungsi:

- mendefinisikan mount saat boot
- mendefinisikan filesystem yang bisa di-mount otomatis

Format umum:

```text
device mount_point fs_type options dump pass
```

Contoh:

```text
UUID=aec067b7-c3cc-4b0d-97da-c4be187204f9 /mnt/backups ext4 defaults 0 2
```

**Field `fstab`**

| Field | Fungsi |
| --- | --- |
| device | device, UUID, atau LABEL |
| mount point | direktori target |
| fs type | tipe filesystem |
| options | opsi mount |
| dump | legacy backup field |
| pass | urutan `fsck` |

**Verifikasi `fstab`**

Setelah mengubah `fstab`:

```bash
sudo mount -a
```

Ini penting untuk mendeteksi typo sebelum reboot.

## UUID dan LABEL

Lebih aman memakai `UUID` atau `LABEL` daripada nama device mentah seperti `/dev/sdb1`.

Lihat `UUID`:

```bash
blkid
lsblk -f
```

Alasan:

- urutan device bisa berubah
- `UUID` lebih stabil untuk boot dan mount otomatis

## Removable Media

Media seperti USB drive sering di-mount otomatis pada desktop.

Pada server atau shell-only environment, admin sering mount manual:

```bash
sudo mount /dev/sdb1 /mnt/usb
```

## Remote Filesystem

Contoh umum:

- NFS
- SMB atau CIFS
- SSHFS

Contoh mount NFS:

```bash
sudo mount -t nfs server:/export /mnt/share
```

Contoh mount CIFS:

```bash
sudo mount -t cifs //server/share /mnt/share -o username=user
```

## Read-Only dan Recovery Workflow

Saat filesystem bermasalah, workflow aman sering dimulai dengan:

1. identifikasi device
2. cek apakah masih mounted
3. unmount jika aman
4. jalankan pemeriksaan yang sesuai

## `fsck`

Contoh untuk filesystem keluarga `ext2/ext3/ext4`:

```bash
sudo fsck /dev/sdb1
sudo fsck.ext4 /dev/sdb1
```

Catatan:

- untuk banyak filesystem, jalankan saat filesystem tidak aktif
- jangan jalankan `fsck` sembarangan pada filesystem yang sedang digunakan
- `XFS` umumnya diperbaiki dengan `xfs_repair`, bukan `fsck.ext4`

## Disk Usage

**`df`**

Lihat kapasitas filesystem:

```bash
df -h
df -i
```

`df -i` berguna untuk mengecek inode exhaustion.

### `du`

Lihat ukuran direktori atau file:

```bash
du -sh /var
du -xh / | sort -h
```

## Troubleshooting

### Mount Gagal

Cek:

```bash
lsblk -f
blkid
sudo dmesg | tail
```

Curigai:

- filesystem type salah
- mount point belum ada
- filesystem rusak
- device salah

### `fstab` Salah

Verifikasi dengan:

```bash
sudo mount -a
```

Curigai:

- typo
- `UUID` salah
- opsi mount tidak cocok

### Tidak Bisa Unmount

Cek:

```bash
lsof +D /mnt/data
fuser -vm /mnt/data
```

### Disk Penuh

Cek:

```bash
df -h
df -i
du -sh /var
du -xh / | sort -h
```

### Filesystem Read-Only Mendadak

Curigai:

- error disk
- corruption
- kernel protection setelah I/O failure

Cek:

```bash
dmesg | tail
mount | grep ' ro[,)]'
```

## Common Mistakes

- mount ke path yang salah
- mengubah `fstab` lalu reboot tanpa `mount -a`
- memakai `/dev/sdX1` di `fstab` tanpa alasan kuat
- menjalankan `mkfs` pada device yang salah
- mengira `df` dan `du` menunjukkan hal yang sama

## Command

```bash
lsblk
lsblk -f
blkid
fdisk -l
mount
findmnt
df -h
df -i
du -sh /var
sudo mount /dev/sdb1 /mnt/data
sudo umount /mnt/data
sudo mkfs.ext4 /dev/sdb1
sudo mount -a
sudo fsck /dev/sdb1
sudo xfs_repair /dev/sdb1
lsof +D /mnt/data
fuser -vm /mnt/data
```

## Operational Notes

**Memilih filesystem**

Filesystem berbeda punya karakteristik berbeda.

- `ext4`: umum, stabil, cocok untuk banyak workload general-purpose.
- `xfs`: kuat untuk filesystem besar dan umum pada RHEL family.
- `btrfs`: punya fitur modern seperti snapshot dan checksum, tetapi operasionalnya perlu dipahami dengan baik.
- `vfat`: umum untuk EFI System Partition dan removable media karena kompatibilitas luas.

Hal yang perlu dipertimbangkan:

- kebutuhan resize online/offline
- dukungan snapshot
- recovery tooling
- workload banyak file kecil atau file besar
- kebutuhan quota
- kompatibilitas distro dan bootloader

**Mount options untuk security**

- `nodev`: device file tidak diperlakukan sebagai device.
- `nosuid`: SUID/SGID bit tidak berlaku.
- `noexec`: executable tidak bisa dijalankan langsung dari filesystem.
- `ro`: read-only.

Options seperti `nodev,nosuid,noexec` sering cocok untuk area user-writable tertentu, tetapi jangan diterapkan membabi buta. Beberapa aplikasi butuh menjalankan file dari path tertentu.

**`fstab` yang aman**

Gunakan UUID atau LABEL untuk filesystem permanen karena device name seperti `/dev/sdb1` bisa berubah antar boot.

Option yang sering berguna:

- `nofail`: boot tetap lanjut walau mount gagal.
- `noauto`: tidak otomatis mount saat boot atau `mount -a`.
- `x-systemd.automount`: systemd membuat automount unit.

Setelah edit `fstab`, test:

```bash
sudo mount -a
findmnt
```

**`df` vs `du`**

`df` membaca penggunaan pada level filesystem. `du` menghitung file yang terlihat dari directory tree.

Jika `df` penuh tetapi `du` tidak menemukan file besar, kemungkinan:

- deleted file masih dibuka process
- mount point menyembunyikan isi directory lama
- reserved blocks
- filesystem metadata overhead
- snapshot atau subvolume menyimpan data lama

Command yang membantu:

```bash
lsof +L1
findmnt
du -xh / --max-depth=1
df -ih
```

**Filesystem repair**

Jangan menjalankan `fsck` pada filesystem yang sedang mounted read-write. Untuk XFS, tool repair utama adalah `xfs_repair` saat filesystem unmounted.
