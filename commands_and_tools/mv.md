# `mv`

**Pengertian**

`mv` memindahkan file/directory atau melakukan rename. Jika source dan destination berada pada filesystem yang sama, operasi biasanya berupa rename metadata; lintas filesystem akan menjadi copy lalu remove.

**Syntax**

```bash
mv [OPTION]... SOURCE DEST
mv [OPTION]... SOURCE... DIRECTORY
```

**Opsi penting**

- `-i`: prompt sebelum overwrite.
- `-n`: jangan overwrite file yang sudah ada.
- `-f`: force overwrite.
- `-v`: tampilkan aksi.
- `-t DIR`: target directory, berguna dengan `xargs`.

**Command umum**

```bash
mv old.txt new.txt
mv app.log /var/tmp/
mv -i *.conf backup/
find . -type f -name "*.log" -print0 | xargs -0 mv -t logs/
```

**Catatan sysadmin/security**

`mv` bisa overwrite file penting jika destination sudah ada. Untuk operasi massal, jalankan dry-run dengan `find ... -print` dulu. Quote path di script: `mv -- "$src" "$dst"`.

