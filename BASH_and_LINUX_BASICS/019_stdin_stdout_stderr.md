# stdin, stdout, & stderr

## 3 Communication Channels

- 0 - stdin (standard input)

    input dari keyboard atau file

- 1 - stdout (standard output)

    output normal, default ke screen

- 2 - stderr (standard error)

    output error, default ke screen

## Redirect stdout ke file

```
du -h IMG_123.jpg > output.txt

du -h IMG_123.jpg 1> output.txt
```

## Redirect stderr ke file

```
du -h IMG_123.jpg 2> error.txt
```

## Redirect stdout dan stderr ke file berbeda
```
du -h IMG_123.jpg > output.txt 2> error.txt

du -h IMG_123.jpg >> output.txt 2>> error.txt

du -h IMG_123.jpg 1>> output.txt 2>> error.txt
```

## Menghilangkan pesan error (stderr -> /dev/null)

```
du -h IMG_123.jpg 2> /dev/null
```

/dev/null adalah "black hole" untuk data, semua yang dikirim ke sini akan dibuang.

## Redirect stderr ke stdout

&1 menunjuk ke current stdout

```
[commands] 2>&1

[commands] > out.txt 2>&1
```

## Redirect stdin

Gunakan < untuk mengambil input dari file (Sebagai stdin)

Contoh program yang menerima dari stdin yaitu `wc -l`


```
wc -l < file.txt

cat - < file.txt > output.txt
```

file.txt sebagai stdin bukan sebagai file.
