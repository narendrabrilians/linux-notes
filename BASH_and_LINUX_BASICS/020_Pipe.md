# Pipe |

Pipe `|` digunakan untuk **mengalirkan output dari satu perintah menjadi input perintah berikutnya**.

## Format

```
command1 | command2 | ... | commandN
```

## Mekanisme

```
[command] -> stdout -> [pipe] -> stdin -> [command]
```

## Contoh
- Hitung jumlah file/folder di direktori:

```bash
ls | wc -l
```

- wc -l akan membaca input dari stdin jika tidak diberikan file.

- Contoh gabungan redirect dan pipe:

```bash
du -h file1.txt file-not-exist.txt 2>&1 > /dev/null | wc -l
```

`du -h file1.txt file-not-exist.txt`

- `du -h file1.txt` kalau file ada, tampil ukuran ke stdout.

- `du -h file-not-exist.txt` karena tidak ada, pesan error ke stderr.

`2>&1`

- Alihkan stderr (2) ke tempat stdout (1) sedang menuju saat itu (terminal).

- Jadi error tetap muncul di terminal.

`> /dev/null`

- Alihkan stdout (1) ke /dev/null.

- Output normal dibuang.

`| wc -l`

- Pipeline (|) hanya membawa stdout, tapi stdout sudah dibuang ke /dev/null.