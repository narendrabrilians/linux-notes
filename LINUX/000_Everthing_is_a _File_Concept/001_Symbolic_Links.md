# Symbolic Link (Symlink)

**Symbolic link (symlink)** adalah file khusus yang menjadi *reference* atau shortcut ke file atau direktori lain.

- Dibuat dengan perintah `ln -s`

- Tidak menyimpan data file asli, hanya referensinya

- Bisa menunjuk ke file maupun direktori

- Kalau target dihapus, symlink akan *broken*

## Cara Membuat

Format umum:

```bash
ln -s target link
```

- `target` → file/direktori tujuan

- `link` → nama symbolic link yang akan dibuat

## Contoh

- Membuat symlink `abc` yang menunjuk ke folder `Desktop`:

    ```bash
    ln -s Desktop/ test
    ```

- Masuk ke dalam symlink (akan diarahkan ke `Desktop`):

    ```bash
    cd test/
    ```

- Jika membuat folder di dalam `abc`, maka folder tersebut akan muncul di `Desktop`.

- Cek symlink dengan `ls -l`:

    ```bash
    ls -l
    ```

    Output biasanya ada huruf **l** di awal:

    ```bash
    lrwxrwxrwx
    ```

- Membuat symlink untuk file:

    ```bash
    ln -s downloads.zip down.zip
    ```