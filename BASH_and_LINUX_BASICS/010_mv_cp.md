# mv & cp

## 🚚 `mv` (move)

Digunakan untuk:

- Memindahkan file atau folder ke lokasi lain

- Mengganti nama file atau folder

### Contoh:

```bash
mv file.txt /home/user/Documents/

mv oldname.txt newname.txt
```

Jika target adalah direktori, file akan dipindahkan ke sana.

Jika target adalah nama baru, file akan di-rename.

## 📄 `cp` (copy)

Digunakan untuk menyalin file atau direktori.

### Contoh:

```bash
cp file.txt backup.txt

cp file.txt /home/user/Documents/
```

### Untuk menyalin folder beserta isinya:

```bash
cp -R folder/ folder-copy/
```

Opsi `-R` (atau `--recursive`) digunakan agar isi folder ikut disalin secara rekursif.