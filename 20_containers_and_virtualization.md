# Containers and Virtualization

## Tujuan Belajar

Chapter ini membahas perbedaan container dan virtual machine dari sudut pandang Linux admin.

Tujuannya:

- memahami konsep dasar container dan virtualization
- mengetahui kapan masing-masing teknologi cocok dipakai
- mengenal area troubleshooting dan security yang umum

## Konsep Dasar

### Virtual Machine

Virtual machine menjalankan guest OS lengkap di atas hypervisor.

Ciri umum:

- setiap VM punya kernel sendiri
- isolasi kuat
- konsumsi resource biasanya lebih besar daripada container

Contoh use case:

- menjalankan distro atau OS berbeda
- isolasi workload yang lebih kuat
- lab multi-server

### Container

Container mengisolasi aplikasi dan dependency, tetapi berbagi kernel host.

Ciri umum:

- lebih ringan
- start lebih cepat
- cocok untuk packaging aplikasi

Contoh use case:

- deployment aplikasi
- CI pipeline
- environment yang konsisten antar mesin

## Perbedaan Inti

| Area | Virtual Machine | Container |
| --- | --- | --- |
| Kernel | Punya kernel sendiri | Berbagi kernel host |
| Resource overhead | Lebih besar | Lebih kecil |
| Boot time | Lebih lambat | Lebih cepat |
| Isolasi | Umumnya lebih kuat | Baik, tetapi berbagi kernel |
| Portability | Baik | Sangat baik untuk aplikasi |

## Teknologi Linux di Balik Container

Container modern banyak bergantung pada:

- namespaces
- cgroups
- filesystem layering

Secara sederhana:

- namespaces memisahkan pandangan process terhadap sistem
- cgroups membatasi resource
- layered filesystem membantu image dan container storage

## Resource Management

Baik pada VM maupun container, admin Linux tetap perlu memperhatikan:

- CPU
- memory
- disk
- network

Command Linux yang tetap penting:

```bash
top
free -h
df -h
ss -tulpn
ip a
```

## Networking

Hal yang sering ditemui:

- port mapping
- bridge networking
- overlay networking pada platform yang lebih kompleks

Masalah umum:

- aplikasi listen hanya di localhost
- port host belum dipublish
- firewall host memblokir traffic

## Storage

Pada container, kita sering membedakan:

- ephemeral container filesystem
- bind mounts
- volumes

Pertanyaan penting:

- apakah data harus tetap ada setelah container dihapus?
- apakah host path aman untuk di-mount?

## Security Notes

Container bukan boundary keamanan absolut.

Poin penting:

- container berbagi kernel host
- host hardening tetap penting
- capability, seccomp, AppArmor, atau SELinux dapat berperan besar
- jangan menjalankan container sebagai root tanpa alasan kuat

## Troubleshooting Dasar

### Aplikasi di Container Tidak Bisa Diakses

Cek:

- apakah process benar-benar jalan?
- apakah port dipublish?
- apakah firewall host mengizinkan?
- apakah aplikasi bind ke alamat yang benar?

### Resource Host Tiba-Tiba Tinggi

Cek:

- process host
- process container
- memory pressure
- disk growth pada image, log, atau volume

### VM Terasa Lambat

Cek:

- overcommit CPU atau memory
- disk I/O host
- ballooning atau swap
- network bottleneck

## Kapan Memilih VM

- butuh kernel terpisah
- butuh menjalankan OS berbeda
- butuh isolasi lebih kuat
- workload lebih cocok sebagai server utuh

## Kapan Memilih Container

- butuh deployment cepat
- butuh environment aplikasi yang konsisten
- butuh density lebih tinggi
- workload adalah service aplikasi yang jelas batasnya
