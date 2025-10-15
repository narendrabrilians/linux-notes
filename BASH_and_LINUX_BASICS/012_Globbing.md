# Globbing

## Penjelasan
Proses Bash mengganti pola (*pattern*) dengan file yang cocok sebelum perintah dieksekusi.

Digunakan untuk akses multiple files dengan wildcard.

## Wildcard
- `*` → 0 atau lebih karakter bebas  

    Contoh:  

        mv *.jpg images/

- `?` → 1 karakter bebas  

    Contoh:  

        echo IMG?5555.*  

    Output:  

        IMG_5555.MOV IMG-5555.SRT

- `[0-9]` → 1 karakter dari 0-9  

    Contoh:

        echo IMG_5[0-9][0-9][0-9].*

## Belajar

- man bash (cari bagian Pathname Expansion)