# echo, pwd, cd, ls

## echo

`echo` digunakan untuk menampilkan teks ke layar (standard output).

### Contoh:

```bash
echo "Kebaikan"
```

```bash
echo -n "Tanpa newline"
```

- `-n`: mencegah penambahan baris baru (`\n`) di akhir output.

## pwd (print working directory)

`pwd` digunakan untuk menampilkan path direktori aktif saat ini.

### Contoh:

```bash
pwd
```

Output:
```
/home/kebaikan
```

Artinya, saat ini kamu sedang berada di direktori `/home/kebaikan`.

## cd (change directory)

`cd` digunakan untuk berpindah direktori.

### Contoh:

- Pindah ke subdirektori `nama-direktori`.


    ```bash
    cd nama-direktori
    ```
- Pindah ke parent directory (naik 1 tingkat ke atas).


    ```bash
    cd ..
    ```

- Pindah ke home directory user saat ini (biasanya `/home/namauser`).

    ```bash
    cd ~
    ```

- Pindah langsung ke direktori `kebaikan` di dalam home user.

    ```bash
    cd ~/kebaikan
    ```

## ls

`ls` digunakan untuk menampilkan daftar file dan folder dalam direktori saat ini.

### Contoh dasar:

- Menampilkan isi direktori aktif.

    ```bash
    ls
    ```

- Menampilkan detail (size, permission, waktu modifikasi).

    ```bash
    ls -l
    ```

- Menampilkan semua file, termasuk yang tersembunyi (diawali titik `.`), dengan format detail.

    ```bash
    ls -al
    ```



### Beberapa opsi penting:

- `-a`: tampilkan semua file, termasuk hidden (`.`)

- `-r`: urutkan secara terbalik (reverse)

- `-t`: urutkan berdasarkan waktu modifikasi (terbaru di atas)

Contoh kombinasi:

```bash
ls -lrt
```

- `-l`: format detail

- `-r`: urutan terbalik

- `-t`: berdasarkan waktu modifikasi

Artinya: tampilkan file dari yang paling lama ke paling baru, lengkap dengan detail.

---

## Belajar

- `man echo`

- `man pwd`

- `help cd`

- `man ls`
