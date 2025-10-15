# sort

`sort` digunakan untuk mengurutkan isi file atau output.

## Contoh

- Urut default (ascending):

    ```bash
    sort users.txt
    ```

- Urut descending:

    ```bash
    sort -r users.txt
    ```

- Urut numerik:

    ```bash
    sort -n numbers.txt
    ```

- Cek apakah file sudah terurut:

    ```bash
    sort -c users.txt
    ```

- Urut berdasarkan kolom ke-2 (misalnya last name):

    ```bash
    sort -k 2 users.txt
    ```

- Dengan pipe:

    ```bash
    cat users.txt | sort
    ```

    ```bash
    cat users.txt | sort -r
    ```

    ```bash
    cat users.txt | sort -k 2
    ```

# uniq

`uniq` digunakan untuk menghapus baris duplikat (hanya bekerja jika baris duplikat **berdampingan**, jadi biasanya harus diurutkan dulu).

## Contoh

- Menghapus duplikat:

    ```bash
    sort users.txt | uniq
    ```

- Mengurutkan sekaligus hapus duplikat:

    ```bash
    sort -u users.txt
    ```
    
    ```bash
    cat users.txt | sort -u
    ```

- Menampilkan baris yang duplikat saja:

    ```bash
    sort users.txt | uniq -d
    ```

    ```bash
    cat users.txt | sort | uniq -d
    ```

  
  
