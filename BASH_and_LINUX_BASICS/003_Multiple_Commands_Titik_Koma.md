# Multiple Commands

## Penjelasan

`command1; command2;` digunakan untuk menjalankan beberapa perintah secara berurutan pada satu baris.

Setiap perintah akan dieksekusi **tanpa memeriksa apakah perintah sebelumnya berhasil atau gagal**.

### Contoh:
```bash
echo "Halo"; pwd; ls
```

Output:

```
Halo
/home/user
file1  file2  folder1
```

Artinya:  

1. Menampilkan teks `"Halo"`  

2. Menampilkan direktori kerja saat ini  

3. Menampilkan isi direktori tersebut  

### Catatan:

- Pemisah `;` tidak peduli hasil perintah sebelumnya, semua perintah tetap dijalankan.

- Jika ingin **hanya menjalankan perintah berikutnya jika yang sebelumnya berhasil**, gunakan `&&`.

- Jika ingin **hanya menjalankan perintah berikutnya jika yang sebelumnya gagal**, gunakan `||`.

### Contoh variasi:

    mkdir test; cd test; touch file1

Membuat folder `test`, masuk ke dalamnya, lalu membuat file `file1`.

## Belajar

- `man bash` (lihat bagian *Lists* → *List terminators*)  

- `help`
