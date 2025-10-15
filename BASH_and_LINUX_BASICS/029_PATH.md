# Environment Variables: PATH

PATH menyimpan **list direktori** yang digunakan sistem untuk **mencari executable programs**.

Direktori-direktori di dalam PATH dipisahkan menggunakan tanda **(:)** dan **dibaca dari kiri ke kanan**.

## Lihat Isi PATH  

```
echo "${PATH}"
```

## Fungsi PATH  
Ketika kamu menjalankan perintah seperti:  

```
cat file.txt  
```

Shell akan mencari **executable file** bernama cat di setiap direktori dalam ${PATH}, **berurutan dari kiri**.  

Jika ditemukan di /bin, maka perintah yang dijalankan adalah:  

```
/bin/cat file.txt
```

## Contoh  

```
echo "${PATH}"  

# /usr/local/bin:/usr/bin:/bin:/usr/local/sbin:/usr/sbin
```

Urutan pencarian:

1. /usr/local/bin

2. /usr/bin

3. /bin

4. /usr/local/sbin

5. /usr/sbin

Executable pertama yang ditemukan akan digunakan.