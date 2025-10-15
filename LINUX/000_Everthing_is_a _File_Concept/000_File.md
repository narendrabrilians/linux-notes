# File

File digunakan untuk menyimpan, mengakses, dan mengelola data di sistem operasi berbasis Unix/Linux.

## Attributes (Disimpan dalam Inode)

- **Size**: ukuran file  
- **Permissions**: hak akses (read, write, execute)  
- **Ownership**: user dan group pemilik  
- **Timestamps**:  
  - Created  
  - Last accessed  
  - Last modified  

## Struktur File di Disk

```
file.txt
  └── (Reference) → Inode (berisi metadata)
         ├── Size: 1.2 KB
         ├── Type: regular file
         ├── Permissions: rw-r--r--
         ├── Owner: user1:group1
         └── Timestamps: created, accessed, modified
             └── (Reference) → Data on Disk
```

- **Data on Disk** bisa tersebar di berbagai lokasi (terutama pada HDD), sehingga perlu dilakukan **defragmentasi** untuk mengoptimalkan performa.

Contoh lain:

```
folder/
  └── (Reference) → Inode (berisi metadata)
         └── (Reference) → file.txt
```

## Jenis File di Unix/Linux

| Tipe File         | Simbol |
|-------------------|--------|
| Ordinary file     | `-`    |
| Directory         | `d`    |
| Symbolic link     | `l`    |
| Character device  | `c`    |
| Block device      | `b`    |
| Named pipe (FIFO) | `p`    |
| Socket            | `s`    |

## Melihat Tipe File

Gunakan perintah berikut untuk melihat tipe file dan detailnya:

```bash
ls -l <nama_folder_atau_file>
```

Contoh output:

```bash
-rw-r--r-- 1 user user 1234 Jul 31 09:00 file.txt
```

- Karakter pertama (`-`) menunjukkan ini adalah **ordinary file**.

### Melihat File Tersembunyi

File yang diawali titik (`.`) adalah file tersembunyi. Gunakan opsi berikut untuk menampilkannya:

```bash
ls -al
# atau
ls -la
# atau
ls -l -a
```