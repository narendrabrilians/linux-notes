# grep

`grep` adalah alat untuk mencari pola (pattern matching) di file atau output perintah.

## Mode pencarian
- **Default (`grep`)**: Menggunakan *regular expression* (regex), sehingga bisa mencari pola kompleks.

- **Fixed string (`grep -F`)**: Mencari teks persis seperti yang ditulis, tanpa menganggapnya regex.

## Cari pola dalam file
```bash
grep 'pattern' file.txt        # regex
```

```bash
grep -F 'pattern' file.txt     # fixed string
```

## Cari pola dari output perintah

```bash
[command] | grep 'pattern'
```

```bash
[command] | grep -F 'pattern'
```

> Hindari digunakan untuk binary data (bukan teks biasa).

### Contoh penggunaan

```bash
ls | grep -F 'file'
```

```bash
ip addr show | grep -F 'inet'
```

```bash
ip addr show | grep -F 'inet' | grep -F '192.168.1.255'
```
