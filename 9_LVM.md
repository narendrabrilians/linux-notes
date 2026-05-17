# LVM

## Ringkasan

Chapter ini membahas Logical Volume Manager atau `LVM` pada Linux.

Cakupan utama:

- konsep `PV`, `VG`, dan `LV`
- workflow pembuatan LVM
- extend dan reduce
- snapshot dasar
- inspeksi dan troubleshooting

## Konsep

`LVM` menambahkan layer abstraksi di atas block device.

Alur konsep:

```text
disk or partition -> PV -> VG -> LV -> filesystem -> mount point
```

Istilah utama:

- `PV`: Physical Volume
- `VG`: Volume Group
- `LV`: Logical Volume

## Keuntungan `LVM`

Use case utama:

- menggabungkan beberapa disk atau partition
- extend storage lebih fleksibel
- memisahkan layout logical dari device fisik
- snapshot untuk kebutuhan tertentu

## Object Dasar

### Physical Volume

`PV` adalah block device yang diinisialisasi untuk `LVM`.

Contoh target:

- `/dev/sdb1`
- `/dev/nvme1n1p1`

### Volume Group

`VG` adalah pool storage yang dibangun dari satu atau lebih `PV`.

### Logical Volume

`LV` adalah volume logical yang dibuat dari `VG`.

Di atas `LV`, admin biasanya membuat filesystem lalu mount ke direktori tertentu.

## Command Inspeksi

### Lihat Ringkasan

```bash
pvs
vgs
lvs
```

### Lihat Detail

```bash
pvdisplay
vgdisplay
lvdisplay
```

### Lihat Layout Device

```bash
lsblk
lsblk -f
```

## Workflow Dasar

### 1. Siapkan Partition

Contoh device:

```text
/dev/sdb1
```

Pastikan partition sudah dibuat dan sesuai.

### 2. Inisialisasi `PV`

```bash
sudo pvcreate /dev/sdb1
```

### 3. Buat `VG`

```bash
sudo vgcreate vgdata /dev/sdb1
```

### 4. Buat `LV`

```bash
sudo lvcreate -L 10G -n lvdata vgdata
```

Atau gunakan seluruh free space:

```bash
sudo lvcreate -l 100%FREE -n lvdata vgdata
```

### 5. Buat Filesystem

```bash
sudo mkfs.ext4 /dev/vgdata/lvdata
```

### 6. Mount

```bash
sudo mkdir -p /mnt/data
sudo mount /dev/vgdata/lvdata /mnt/data
```

### 7. Tambahkan ke `fstab`

Gunakan `UUID` bila sesuai:

```bash
blkid /dev/vgdata/lvdata
```

Contoh entry:

```text
UUID=<uuid> /mnt/data ext4 defaults 0 2
```

Verifikasi:

```bash
sudo mount -a
```

## Extend `LV`

### Extend Logical Volume

```bash
sudo lvextend -L +5G /dev/vgdata/lvdata
```

Atau gunakan semua free extents:

```bash
sudo lvextend -l +100%FREE /dev/vgdata/lvdata
```

### Extend Filesystem `ext4`

```bash
sudo resize2fs /dev/vgdata/lvdata
```

### Extend Filesystem `xfs`

Untuk `xfs`, extend dilakukan pada mount point:

```bash
sudo xfs_growfs /mnt/data
```

## Reduce `LV`

Reduce lebih berisiko daripada extend.

Workflow umum untuk `ext4`:

1. backup
2. unmount
3. `e2fsck`
4. shrink filesystem atau gunakan resize otomatis dari `LVM`
5. reduce `LV`
6. mount kembali

Contoh:

```bash
sudo umount /mnt/data
sudo e2fsck -f /dev/vgdata/lvdata
sudo lvreduce --resizefs -L 8G /dev/vgdata/lvdata
sudo mount /dev/vgdata/lvdata /mnt/data
```

Catatan:

- `xfs` tidak mendukung shrink umum seperti `ext4`
- verifikasi filesystem type sebelum melakukan reduce
- jika tidak memakai `--resizefs`, shrink filesystem harus dilakukan dulu sebelum mengecilkan `LV`

## Menambah `PV` ke `VG`

Jika ada disk atau partition baru:

```bash
sudo pvcreate /dev/sdc1
sudo vgextend vgdata /dev/sdc1
```

Setelah itu, free space `VG` bertambah dan bisa dipakai untuk extend `LV`.

## Menghapus `LVM`

Urutan umum:

1. unmount filesystem
2. hapus `LV`
3. hapus `VG`
4. hapus `PV`

Contoh:

```bash
sudo umount /mnt/data
sudo lvremove /dev/vgdata/lvdata
sudo vgremove vgdata
sudo pvremove /dev/sdb1
```

## Snapshot

Snapshot membuat salinan point-in-time berbasis `LVM`.

Contoh:

```bash
sudo lvcreate -L 2G -s -n lvdata-snap /dev/vgdata/lvdata
```

Use case:

- backup preparation
- perubahan berisiko
- maintenance tertentu

Catatan:

- snapshot butuh space sendiri
- snapshot penuh dapat menjadi masalah

## `LVM` dan Boot

`LVM` sering dipakai untuk root filesystem, tetapi butuh dukungan boot yang benar:

- bootloader
- kernel
- `initramfs`

Jika root berada di `LVM`, `initramfs` harus mampu mengenali `LVM` saat boot.

## Troubleshooting

### `VG` atau `LV` Tidak Terlihat

Cek:

```bash
pvs
vgs
lvs
lsblk
```

Curigai:

- device belum ada
- metadata `LVM` bermasalah
- `LVM` belum diaktifkan di environment recovery

### Extend Berhasil Tapi Filesystem Tidak Bertambah

Curigai filesystem belum di-resize.

Cek:

```bash
lsblk -f
df -h
```

Lalu jalankan:

```bash
sudo resize2fs /dev/vgdata/lvdata
```

Atau:

```bash
sudo xfs_growfs /mnt/data
```

### Reduce Berisiko

Sebelum reduce:

- verifikasi filesystem type
- backup
- unmount
- `e2fsck` untuk `ext4`
- jangan reduce volume berformat `XFS`

### Sistem Tidak Boot Setelah Perubahan `LVM`

Cek:

- `fstab`
- `initramfs`
- device path atau `UUID`
- log boot dari recovery environment

## Common Mistakes

- membuat filesystem sebelum `LV` final tetapi lupa resize setelah extend
- menjalankan reduce tanpa backup
- memakai `xfs` lalu mengira bisa shrink seperti `ext4`
- menghapus `PV` atau `VG` tanpa memeriksa dependency
- mengubah `fstab` tanpa verifikasi `mount -a`

## Command

```bash
pvs
vgs
lvs
pvdisplay
vgdisplay
lvdisplay
sudo pvcreate /dev/sdb1
sudo vgcreate vgdata /dev/sdb1
sudo lvcreate -L 10G -n lvdata vgdata
sudo lvextend -L +5G /dev/vgdata/lvdata
sudo resize2fs /dev/vgdata/lvdata
sudo xfs_growfs /mnt/data
sudo lvreduce --resizefs -L 8G /dev/vgdata/lvdata
sudo vgextend vgdata /dev/sdc1
sudo lvremove /dev/vgdata/lvdata
sudo vgremove vgdata
sudo pvremove /dev/sdb1
```
