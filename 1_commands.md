# Core Commands

## Ringkasan

Chapter ini adalah referensi command dasar Linux.

Cakupan utama:

- navigasi filesystem
- manipulasi file dan direktori
- pencarian file dan text
- redirection, pipeline, dan text processing
- environment shell dan exit code

## Mendapatkan Bantuan

### `man`

Melihat manual page:

```bash
man ls
man grep
```

Kegunaan:

- melihat deskripsi command
- melihat opsi resmi
- melihat contoh dan file terkait

### `help`

Untuk shell builtin tertentu:

```bash
help cd
help export
```

Perlu diingat:

- `man` biasa dipakai untuk command umum
- `help` berguna untuk builtin Bash

## Navigasi Dasar

### `pwd`

Menampilkan current working directory:

```bash
pwd
```

### `cd`

Berpindah direktori:

```bash
cd /etc
cd ..
cd ~
cd ~/Documents
```

Pola yang sering dipakai:

- `cd ..` naik satu level
- `cd ~` ke home directory
- `cd -` kembali ke direktori sebelumnya

### `ls`

Melihat isi direktori:

```bash
ls
ls -l
ls -a
ls -al
ls -lh
ls -lrt
```

Opsi umum:

- `-l` detail format
- `-a` tampilkan hidden files
- `-h` human-readable size
- `-r` reverse order
- `-t` sort by modification time

## Path: Absolute vs Relative

### Absolute Path

Path absolut dimulai dari `/`.

Contoh:

```text
/etc/ssh/sshd_config
/var/log/syslog
```

### Relative Path

Path relatif dihitung dari current working directory.

Contoh:

```text
../logs/app.log
./script.sh
```

Path absolut biasanya lebih aman untuk script dan automation.

## Membuat File dan Direktori

### `touch`

Membuat file kosong atau memperbarui timestamp:

```bash
touch file.txt
touch file1.txt file2.txt
```

Perilaku:

- jika file belum ada, file dibuat
- jika file sudah ada, timestamp diperbarui

### `mkdir`

Membuat direktori:

```bash
mkdir data
mkdir dir1 dir2
mkdir -p project/src/config
```

`-p` berguna untuk membuat parent directory yang belum ada.

## Menyalin, Memindah, dan Menghapus

### `cp`

Menyalin file:

```bash
cp file.txt backup.txt
cp file.txt /tmp/
cp file1.txt file2.txt /tmp/
cp -r folder/ folder-copy/
```

Gunakan `-r` atau `-R` untuk direktori.

### `mv`

Memindah atau rename:

```bash
mv file.txt /tmp/
mv oldname.txt newname.txt
mv dir-lama dir-baru
```

### `rm`

Menghapus file:

```bash
rm file.txt
rm file1.txt file2.txt
rm *.txt
rm -r old-folder/
rm -rf old-folder/
```

Catatan penting:

- `rm -r` untuk direktori
- `rm -f` memaksa tanpa prompt
- `rm -rf` sangat berbahaya jika path salah

### `rmdir`

Menghapus direktori kosong:

```bash
rmdir empty-dir
```

## Globbing

Shell melakukan expansion sebelum command dijalankan.

Contoh:

```bash
ls *.txt
mv *.jpg images/
rm temp*
```

Pattern umum:

- `*` cocok dengan banyak karakter
- `?` cocok satu karakter
- `[abc]` cocok salah satu karakter
- `[0-9]` cocok rentang digit

Globbing sangat berguna, tetapi berbahaya jika dipakai pada command destruktif tanpa verifikasi.

## Mencari File

### `find`

Mencari file dan direktori:

```bash
find . -name "*.txt"
find /var/log -type f
find . -type d
find . -iname "config*"
find . -mtime -7
find . -size +10M
```

Contoh penghapusan:

```bash
find . -name "*.tmp" -delete
```

Gunakan `find` dengan hati-hati jika dikombinasikan dengan delete.

## Melihat Isi File

### `cat`

Melihat seluruh isi file:

```bash
cat file.txt
cat file1.txt file2.txt
cat -n file.txt
```

`cat` cocok untuk file kecil.

### `less`

Membaca file panjang dengan nyaman:

```bash
less file.txt
less /var/log/syslog
```

Navigasi umum di `less`:

- `Space` maju
- `b` mundur
- `/keyword` cari ke depan
- `n` hasil berikutnya
- `q` keluar

### `head`

Menampilkan awal file:

```bash
head file.txt
head -n 5 file.txt
```

### `tail`

Menampilkan akhir file:

```bash
tail file.txt
tail -n 20 file.txt
tail -f /var/log/syslog
```

`tail -f` sangat penting untuk monitoring log secara real-time.

## Mengukur Ukuran dan Jumlah

### `wc`

Menghitung line, word, dan byte:

```bash
wc file.txt
wc -l file.txt
wc -w file.txt
wc -c file.txt
```

### `du`

Melihat disk usage:

```bash
du -h .
du -sh .
du -sh /var/log
```

`du` menunjukkan ukuran yang dipakai di filesystem.

### `df`

Melihat penggunaan filesystem:

```bash
df -h
df -h /
```

Bedakan:

- `du` untuk ukuran file dan direktori
- `df` untuk kapasitas filesystem

## Editing Dasar

### `nano`

Editor terminal yang ramah pemula:

```bash
nano file.txt
nano /etc/hosts
```

Shortcut umum:

- `Ctrl + O` save
- `Ctrl + X` keluar
- `Ctrl + W` search

## Redirection

### Output ke File

Menimpa file:

```bash
echo "hello" > file.txt
ls -l > listing.txt
```

Append ke file:

```bash
echo "world" >> file.txt
```

### stderr

Mengalihkan error:

```bash
command 2> error.log
```

Gabungkan stdout dan stderr:

```bash
command > output.log 2>&1
command >> output.log 2>&1
```

Buang output:

```bash
command > /dev/null 2>&1
```

## Pipe

Pipe mengirim output command pertama ke input command berikutnya.

Contoh:

```bash
ls -l | less
ip a | grep inet
ps aux | grep nginx
```

Pipeline adalah salah satu konsep paling penting di shell.

## `tee`

`tee` menampilkan output ke terminal sekaligus menulis ke file.

```bash
ls -l | tee listing.txt
journalctl -u sshd | tee ssh-log.txt
```

Append:

```bash
command | tee -a output.log
```

## Sorting dan Deduplication

### `sort`

```bash
sort file.txt
sort -r file.txt
sort -n numbers.txt
sort -k2 names.txt
```

### `uniq`

```bash
uniq sorted.txt
sort file.txt | uniq
sort file.txt | uniq -c
sort file.txt | uniq -d
```

Catatan penting:

- `uniq` bekerja baik jika duplicate line berdekatan
- karena itu, `sort | uniq` sangat umum

## Searching Text

### `grep`

Mencari text:

```bash
grep "root" /etc/passwd
grep -i "error" app.log
grep -n "main" script.sh
grep -v "nologin" /etc/passwd
grep -r "TODO" project/
grep -F "literal.string" file.txt
```

Opsi penting:

- `-i` case-insensitive
- `-n` tampilkan line number
- `-v` invert match
- `-r` recursive
- `-F` fixed string

### `rg`

Jika tersedia, `rg` atau ripgrep sering lebih cepat dan nyaman:

```bash
rg "TODO" .
rg "sshd_config" /etc
```

## Transformasi Text

### `tr`

Transformasi karakter:

```bash
echo "bash" | tr 'a-z' 'A-Z'
echo "BASH" | tr 'A-Z' 'a-z'
echo "abc123" | tr -d '0-9'
```

`tr` bekerja pada stream karakter.

### `cut`

Mengambil kolom atau karakter tertentu:

```bash
cut -d: -f1 /etc/passwd
cut -c1-10 file.txt
```

Contoh:

- `-d:` menentukan delimiter `:`
- `-f1` ambil field pertama

### `rev`

Membalik isi per line:

```bash
echo "bash" | rev
```

## Text Processing Lebih Lanjut

### `awk`

`awk` sangat kuat untuk memproses text berbasis field.

Contoh:

```bash
awk '{print $1}' file.txt
awk -F: '{print $1}' /etc/passwd
uptime | awk '{print $1}'
```

Konsep penting:

- `$1` field pertama
- `$NF` field terakhir
- `NF` jumlah field
- `-F` field delimiter

### `sed`

`sed` berguna untuk stream editing.

Contoh:

```bash
echo "hello world" | sed 's/world/bash/'
echo "world world" | sed 's/world/bash/g'
sed -n '1,10p' file.txt
sed '/error/d' file.txt
```

Gunakan hati-hati saat mengubah file langsung:

```bash
sed -i 's/old/new/g' config.txt
```

## Command Chaining

### `;`

Jalankan semua command berurutan, tanpa peduli sukses atau gagal:

```bash
echo "hello"; pwd; ls
```

### `&&`

Jalankan command kedua hanya jika command pertama sukses:

```bash
mkdir test && cd test
```

### `||`

Jalankan command kedua hanya jika command pertama gagal:

```bash
grep "root" file.txt || echo "tidak ditemukan"
```

## Environment Variables

Melihat shell yang dipakai:

```bash
echo $SHELL
```

Melihat `PATH`:

```bash
echo $PATH
```

Set variable untuk shell saat ini:

```bash
MYVAR="hello"
echo "$MYVAR"
```

Export ke child process:

```bash
export MYVAR="hello"
```

Tambahkan ke `PATH`:

```bash
export PATH="$PATH:/usr/local/bin"
```

Environment variables sangat penting untuk:

- script
- cron
- debugging
- build tools

## Exit Code

Melihat exit code command terakhir:

```bash
echo $?
```

Aturan umum:

- `0` berarti sukses
- selain `0` berarti ada kegagalan atau kondisi khusus

Exit code penting saat membuat script dan automation.

## Common Mistakes

- memakai `rm -rf` tanpa verifikasi path
- mengira `du` dan `df` itu sama
- memakai path relatif di script atau cron
- lupa quote pada variable yang mengandung whitespace
- langsung mengubah file dengan `sed -i` tanpa backup
- mengira semua output error ikut masuk ke `>`

## Command Penting

```bash
pwd
cd
ls -al
touch
mkdir -p
cp
mv
rm
find
cat
less
head
tail -f
wc
du -sh
df -h
grep
awk
sed
sort
uniq
tee
```

## Ringkasan Command

```bash
pwd
cd
ls -al
touch
mkdir -p
cp
mv
rm
find
cat
less
head
tail -f
wc
du -sh
df -h
grep
awk
sed
sort
uniq
tee
```
