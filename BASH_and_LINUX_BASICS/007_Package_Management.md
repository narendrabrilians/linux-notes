# Package Management

## Pengertian

Package management adalah sistem yang digunakan di Unix/Linux untuk mengelola software dalam bentuk package.

Dengan package manager, kita dapat menginstall, menghapus, memperbarui, dan mencari software melalui command-line.

## Cara Kerja

- Sistem terhubung ke **centralized repositories**.

- Repositori ini menyimpan daftar **available packages**, termasuk:

  - Versi yang tersedia

  - Dependency (ketergantungan antar package)

- Informasi ini digunakan untuk:

  - Menginstall update

  - Menginstall software tambahan

## Contoh Package Manager

- `apt` → digunakan di Ubuntu, Debian, dan turunannya
- `dnf` → digunakan di CentOS, Fedora, dan RHEL