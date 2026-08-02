# Access Control and Hardening

## Tujuan Belajar

Cakupan: access control tambahan di luar permission dasar, file attributes, kernel runtime tuning dengan `sysctl`, AppArmor, dan baseline hardening.

List pembahasan:

- ACL untuk permission yang lebih granular
- file attributes seperti immutable dan append-only
- `sysctl` untuk kernel runtime parameters
- AppArmor sebagai Linux Security Module
- baseline hardening yang tetap realistis untuk server Linux

## ACL

ACL atau Access Control List memberi permission tambahan di luar model owner/group/others. ACL berguna saat satu file atau directory perlu akses khusus untuk user atau group tertentu tanpa mengubah ownership utama.

Command utama:

```bash
getfacl file.txt
setfacl -m u:alice:r file.txt
setfacl -m g:developers:rwX project/
setfacl -d -m g:developers:rwX project/
setfacl -b file.txt
```

Arti:

- `getfacl`: melihat ACL.
- `setfacl -m`: modify ACL.
- `setfacl -d`: default ACL untuk directory.
- `setfacl -b`: hapus extended ACL.
- `X`: execute hanya untuk directory atau file yang sudah executable.

Default ACL hanya berlaku untuk child baru di dalam directory. Ia tidak otomatis mengubah file yang sudah ada.

## ACL Mask

ACL punya mask yang membatasi effective permission untuk named user, named group, dan group class.

Contoh:

```bash
getfacl project/
setfacl -m m::rwx project/
```

Jika ACL terlihat benar tetapi user tetap tidak punya write, cek `mask::`. Effective permission bisa lebih kecil daripada permission entry yang terlihat.

## File Attributes

File attributes memberi flag tambahan pada filesystem tertentu. Dua flag yang sering ditemui:

- immutable: file tidak bisa diubah, dihapus, rename, atau dibuat hard link biasa selama flag aktif.
- append-only: file hanya bisa ditambah isinya, cocok untuk beberapa skenario log khusus.

Command:

```bash
lsattr file.txt
sudo chattr +i file.txt
sudo chattr -i file.txt
sudo chattr +a audit.log
sudo chattr -a audit.log
```

Catatan:

- Tidak semua filesystem mendukung attribute yang sama.
- Root pun bisa dibatasi oleh immutable flag sampai flag dilepas.
- Attribute bukan pengganti backup, audit, atau access control yang benar.

## `sysctl`

`sysctl` membaca dan mengubah kernel parameters yang diekspos lewat `/proc/sys`.

Contoh:

```bash
sysctl kernel.hostname
sysctl net.ipv4.ip_forward
sudo sysctl -w net.ipv4.ip_forward=1
```

Persistent config umum:

```bash
/etc/sysctl.conf
/etc/sysctl.d/*.conf
```

Load ulang:

```bash
sudo sysctl --system
```

Hati-hati: dokumentasi kernel sendiri mengingatkan bahwa beberapa parameter dapat merusak stabilitas atau keamanan sistem jika diubah tanpa memahami efeknya.

## AppArmor

AppArmor adalah Linux Security Module dengan model Mandatory Access Control berbasis profile program. Jika sebuah program punya profile enforced, akses program dibatasi oleh policy profile selain permission UNIX biasa.

Mode umum:

- enforce: policy diterapkan dan pelanggaran dicatat.
- complain: pelanggaran dicatat tetapi tidak diblokir.
- unconfined: program tidak dibatasi profile AppArmor tertentu.

Command umum pada distro yang menyediakan `apparmor-utils`:

```bash
sudo apparmor_status
sudo aa-status
sudo aa-complain /path/to/program
sudo aa-enforce /path/to/program
sudo systemctl reload apparmor
```

Profile biasanya berada di:

```text
/etc/apparmor.d/
```

AppArmor berbeda dari SELinux dalam model operasional. SELinux umumnya type/label-based. AppArmor umumnya path/profile-based. Keduanya adalah MAC, tetapi cara troubleshooting dan policy authoring berbeda.

## Baseline Hardening

Baseline hardening bukan satu command ajaib. Ini proses mengurangi attack surface dan membuat perubahan bisa diaudit.

Checklist awal:

- patch package dari repository terpercaya
- gunakan SSH key dan batasi password login bila sesuai
- batasi `sudo` dengan least privilege
- aktifkan firewall host sesuai kebutuhan service
- hapus service yang tidak diperlukan
- cek user dan group yang punya privilege tinggi
- gunakan log rotation dan central logging untuk host penting
- gunakan auditd untuk file atau aksi sensitif
- cek permission file secret
- gunakan ACL/SELinux/AppArmor bila sesuai distro dan kebutuhan

## Common Mistakes

- memakai ACL untuk menutupi ownership yang salah
- lupa ACL mask membatasi effective permission
- memakai `chattr +i` lalu lupa saat maintenance
- copy file tanpa mempertahankan ACL/attributes saat backup
- mengubah `sysctl` dari blog random tanpa membaca dokumentasi kernel/distro
- menonaktifkan AppArmor atau SELinux sebagai solusi permanen pertama

## Referensi

- Linux man-pages `getfacl`: https://man7.org/linux/man-pages/man1/getfacl.1.html
- Linux kernel sysctl documentation: https://www.kernel.org/doc/html/latest/admin-guide/sysctl/
- AppArmor kernel documentation: https://www.kernel.org/doc/html/latest/admin-guide/LSM/apparmor.html
- Ubuntu AppArmor documentation: https://documentation.ubuntu.com/server/how-to/security/apparmor/
- CIS Benchmarks: https://www.cisecurity.org/cis-benchmarks

