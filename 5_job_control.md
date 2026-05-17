# Job Control

## Ringkasan

Chapter ini membahas job control pada shell interaktif.

Cakupan utama:

- job dan process
- foreground dan background
- suspend, resume, dan terminate
- `jobs`, `fg`, `bg`, `nohup`, dan `disown`

## Konsep Dasar

### Apa Itu Job

Di Bash, job adalah command atau pipeline yang sedang dikelola oleh shell.

Satu job bisa terdiri dari:

- satu process
- beberapa process yang terhubung dengan pipe

Contoh:

```bash
cat file.txt | wc -l
```

Pada contoh itu:

- `cat` adalah process
- `wc` adalah process
- Bash dapat memperlakukan pipeline itu sebagai satu job

### Apa Bedanya Job dan Process

Perbedaan sederhananya:

- process adalah unit eksekusi yang dikenal kernel
- job adalah cara shell mengelompokkan satu atau lebih process untuk keperluan shell interaktif

Jadi:

- kernel berpikir dalam PID dan signal
- Bash berpikir dalam job ID seperti `%1`, `%2`, dan seterusnya

## Foreground dan Background

### Foreground Job

Secara default, command berjalan sebagai foreground job.

Artinya:

- shell menunggu command selesai
- terminal terikat ke command itu
- keyboard input biasanya masuk ke command tersebut

Contoh:

```bash
sleep 30
```

Selama `sleep 30` berjalan, shell biasanya tidak menerima command baru pada sesi itu.

### Background Job

Background job berjalan tanpa terus mengikat prompt shell.

Kita bisa membuat command langsung berjalan di background dengan menambahkan `&`.

Contoh:

```bash
ping -c 10 google.com &
```

Saat dijalankan, Bash biasanya menampilkan sesuatu seperti:

```text
[1] 3456
```

Artinya:

- `[1]` adalah job ID
- `3456` adalah PID process utama

Shell kemudian mengembalikan prompt sehingga kita bisa menjalankan command lain.

### Catatan Penting tentang Background

Walaupun command berjalan di background:

- output masih bisa muncul di terminal
- command tetap terkait dengan session shell saat ini

Jika tidak ingin output mengotori terminal, kita biasanya melakukan redirection:

```bash
ping google.com > output.txt 2>&1 &
```

## Melihat Daftar Job

Gunakan:

```bash
jobs
```

Contoh output:

```text
[1]+  Running    ping -c 10 google.com &
```

Arti bagian output:

- `[1]` adalah job ID
- `+` berarti current job
- `Running` adalah status job
- sisanya adalah command yang sedang dikelola

Opsi yang sering berguna:

```bash
jobs -l
jobs -p
```

`jobs -l` menampilkan PID.
`jobs -p` menampilkan PID saja.

## Membawa Job ke Foreground

Gunakan:

```bash
fg %1
```

Jika hanya ada satu job aktif, sering cukup:

```bash
fg
```

Setelah itu, job kembali mengambil alih terminal sebagai foreground job.

## Mengirim Job ke Background

Jika command sudah berjalan di foreground dan ingin dipindahkan ke background:

1. suspend dulu dengan `Ctrl + Z`
2. lanjutkan di background dengan `bg`

Contoh alur:

```bash
ping google.com
```

Lalu tekan:

```text
Ctrl + Z
```

Bash biasanya menampilkan status job ter-suspend.

Kemudian jalankan:

```bash
bg %1
```

Atau jika hanya ada satu job:

```bash
bg
```

## Suspend dan Resume

### `Ctrl + Z`

`Ctrl + Z` biasanya mengirim signal `SIGTSTP` ke foreground job.

Akibatnya:

- process dihentikan sementara
- shell mendapatkan kembali kontrol terminal

Ini berbeda dari `Ctrl + C`, yang biasanya menghentikan process.

### `bg`

`bg` melanjutkan job yang di-suspend agar berjalan di background.

### `fg`

`fg` melanjutkan job agar berjalan lagi di foreground.

### `SIGCONT`

Saat job yang suspend dilanjutkan, sistem menggunakan `SIGCONT`.

## Signal yang Paling Relevan untuk Job Control

| Signal | Kegunaan umum |
| --- | --- |
| `SIGINT` | Interrupt, biasanya dari `Ctrl + C` |
| `SIGTSTP` | Suspend interaktif, biasanya dari `Ctrl + Z` |
| `SIGCONT` | Melanjutkan process yang ter-suspend |
| `SIGTERM` | Meminta process berhenti secara normal |
| `SIGKILL` | Menghentikan process secara paksa |

## `Ctrl + C` vs `Ctrl + Z`

| Aksi | Efek umum |
| --- | --- |
| `Ctrl + C` | Mengirim `SIGINT`, biasanya menghentikan foreground process |
| `Ctrl + Z` | Mengirim `SIGTSTP`, menghentikan sementara foreground process |

Gunakan `Ctrl + Z` jika ingin pause.
Gunakan `Ctrl + C` jika memang ingin menghentikan.

## Menghentikan Job

Kita bisa menghentikan job dengan:

```bash
kill %1
```

Secara default ini biasanya mengirim `SIGTERM`.

Jika job tidak berhenti, kita bisa memakai signal yang lebih keras:

```bash
kill -9 %1
```

Tetapi `SIGKILL` sebaiknya jadi pilihan terakhir karena process tidak diberi kesempatan cleanup.

Kita juga bisa memakai PID:

```bash
kill 3456
```

## Job Control dan Pipeline

Job control sangat berguna untuk pipeline karena satu command shell bisa terdiri dari beberapa process.

Contoh:

```bash
yes "data" | head
```

Shell dapat memperlakukan pipeline itu sebagai satu job, walaupun kernel tetap melihat beberapa process berbeda.

## Menjaga Command Tetap Jalan Saat Terminal Ditutup

Background job biasa masih bisa terpengaruh saat shell ditutup.

Untuk kasus ini, beberapa tool penting adalah:

### `nohup`

`nohup` membantu menjalankan command agar tidak berhenti saat session berakhir.

Contoh:

```bash
nohup long-task.sh > nohup.out 2>&1 &
```

### `disown`

Setelah job berjalan di shell, kita bisa melepasnya dari tabel job shell dengan:

```bash
disown %1
```

Ini berguna jika job sudah terlanjur dijalankan dan kita ingin shell tidak lagi mengelolanya.

### `tmux` dan `screen`

Untuk pekerjaan yang lebih serius, `tmux` atau `screen` sering lebih baik dibanding hanya mengandalkan background job.

Kenapa:

- session bisa di-attach kembali
- output tetap bisa dipantau
- lebih nyaman untuk administrasi remote

## Kapan Pakai Tool yang Mana

Gunakan:

- `&` untuk task cepat di background
- `fg` dan `bg` untuk memindah state job interaktif
- `nohup` jika command harus tahan saat shell logout
- `tmux` atau `screen` untuk pekerjaan admin yang panjang

## Common Mistakes

- mengira background job otomatis aman saat terminal ditutup
- memakai `Ctrl + Z` lalu lupa ada process suspend
- langsung memakai `kill -9` tanpa mencoba `SIGTERM`
- mengandalkan job ID padahal sudah pindah shell atau session

## Command Penting

```bash
jobs
jobs -l
fg %1
bg %1
kill %1
nohup command > output.log 2>&1 &
disown %1
```

## Ringkasan Command

```bash
jobs
jobs -l
fg %1
bg %1
kill %1
nohup command > output.log 2>&1 &
disown %1
```
