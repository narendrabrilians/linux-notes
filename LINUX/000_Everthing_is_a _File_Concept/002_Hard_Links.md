# Hard Link

**Hard link** adalah file yang mereferensikan *inode* yang sama dengan file lain. Dengan kata lain, satu data bisa diakses melalui beberapa nama file.

- File utama dan hard link menunjuk ke *inode* yang sama

- Perubahan isi file akan terlihat di semua hard link

- Nama file di filesystem sebenarnya sudah termasuk hard link

- Dibuat dengan perintah `ln target hardlink`

- Tidak bisa digunakan untuk direktori

- Jika salah satu file dihapus, data tetap ada selama masih ada hard link lain yang menunjuk ke inode tersebut

## Contoh

- Misal `file.txt` memiliki inode **X**

    file.txt → inode X

    hardlink.txt → inode X (sama dengan file.txt)

- Membuat hard link dari `file.txt` ke `Desktop/test.txt`

    ```bash
    ln file.txt /Desktop/hardlink.txt
    ```

- Membuat copy file dengan hard link (hemat ruang karena berbagi inode)

    ```bash
    cp -al source dest
    ```

- Contoh membuat copy hard link dari `Desktop/` ke `lokasi/target`

    ```bash
    cp -al Desktop/ lokasi/target
    ```