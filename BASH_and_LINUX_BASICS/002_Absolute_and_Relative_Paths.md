# Absolute & Relative Paths

## Absolute Paths

**Absolute path** adalah path lengkap yang dimulai dari root direktori (`/`). Path ini menunjukkan lokasi file atau folder secara penuh di dalam filesystem.

### Ciri:

- Selalu dimulai dengan `/` atau `~`

- Tidak tergantung pada posisi direktori saat ini

### Contoh:

- Path lengkap ke direktori `user` di dalam `/home`.

    ```bash
    /home/user
    ```

- Path ke direktori `Desktop` di dalam home direktori user saat ini (simbol `~` mewakili `/home/namauser`).

    ```bash
    ~/Desktop
    ```

## Relative Paths

**Relative path** adalah path yang ditentukan relatif terhadap direktori aktif saat ini (current working directory).

### Ciri:

- Tidak dimulai dengan `/`

- Lokasinya tergantung dari posisi direktori saat ini

- Lebih ringkas untuk navigasi lokal

### Contoh:

```bash
./Desktop
```

Akses folder `Desktop` dari direktori saat ini (`.` berarti current directory).

```bash
Desktop
```

Sama seperti `./Desktop`, yaitu folder `Desktop` di dalam direktori saat ini.

```bash
../Desktop
```

Akses folder `Desktop` dari parent directory (`..` berarti naik satu tingkat ke atas).