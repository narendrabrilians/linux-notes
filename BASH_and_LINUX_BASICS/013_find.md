# find

Mencari file/direktori sesuai kriteria.

## Contoh

- Semua file & folder di current directory:

    ```
    find .
    ```

- Semua file saja:  

    ```
    find . -type f
    ```
- Semua folder saja:  

    ```
    find . -type d
    ```
- File dimodifikasi < 7 hari terakhir:  

    ```
    find . -type f -mtime -7
    ```
- File berukuran > 10 MB:  

    ```
    find . -type f -size +10M
    ```
