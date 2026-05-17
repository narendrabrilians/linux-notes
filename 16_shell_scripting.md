# Shell Scripting

## Tujuan Belajar

Chapter ini memperkenalkan shell scripting untuk kebutuhan admin Linux.

Tujuannya:

- mengotomasi tugas berulang
- memahami struktur script Bash sederhana
- menulis script yang lebih aman dan mudah di-debug

## Kapan Dipakai

Shell script cocok untuk:

- backup sederhana
- rotasi file
- health check
- task rutin melalui cron
- glue logic antar command Linux

Jika logic mulai kompleks atau banyak parsing data terstruktur, Python sering lebih cocok.

## Script Pertama

```bash
#!/usr/bin/env bash

echo "Hello from Bash"
```

Menjalankan script:

```bash
chmod +x script.sh
./script.sh
```

Atau:

```bash
bash script.sh
```

## Struktur Dasar

### Shebang

```bash
#!/usr/bin/env bash
```

Shebang memberitahu interpreter apa yang dipakai saat file dieksekusi langsung.

### Komentar

```bash
# ini komentar
```

### Variabel

```bash
name="narendra"
echo "$name"
```

Gunakan kutip ganda saat menampilkan variabel agar whitespace tidak pecah sembarangan.

## Exit Code

Di Linux, command mengembalikan exit code:

- `0` berarti sukses
- selain `0` berarti gagal atau ada kondisi khusus

Contoh:

```bash
ls /tmp
echo $?
```

Dalam script, exit code sangat penting untuk flow control dan automation.

## Positional Parameters

```bash
#!/usr/bin/env bash

echo "Argumen pertama: $1"
echo "Argumen kedua: $2"
echo "Jumlah argumen: $#"
```

Menjalankan:

```bash
./script.sh file1.txt file2.txt
```

## Conditional

```bash
#!/usr/bin/env bash

if [ -f "/etc/passwd" ]; then
  echo "file ada"
else
  echo "file tidak ada"
fi
```

Contoh lain:

```bash
if [ "$EUID" -ne 0 ]; then
  echo "jalankan sebagai root"
  exit 1
fi
```

## Loop

### For Loop

```bash
for user in alice bob carol; do
  echo "$user"
done
```

### While Loop

```bash
count=1

while [ "$count" -le 3 ]; do
  echo "iterasi $count"
  count=$((count + 1))
done
```

## Function

```bash
backup_file() {
  local src="$1"
  cp "$src" "$src.bak"
}
```

Memanggil function:

```bash
backup_file /etc/hosts
```

## Safer Bash Defaults

Untuk banyak script admin, pola awal yang aman adalah:

```bash
#!/usr/bin/env bash
set -euo pipefail
```

Arti singkat:

- `-e` berhenti saat command gagal
- `-u` error jika variabel belum diset
- `pipefail` membuat pipeline gagal jika salah satu command gagal

Gunakan dengan paham, karena perilakunya bisa mengejutkan pada script tertentu.

## Debugging Script

Menjalankan dengan trace:

```bash
bash -x script.sh
```

Atau di dalam script:

```bash
set -x
```

Ini sangat membantu untuk melihat urutan command yang benar-benar dijalankan.

## Contoh Praktik

### Cek Disk Usage

```bash
#!/usr/bin/env bash
set -euo pipefail

threshold=80
usage=$(df / | awk 'NR==2 {gsub("%","",$5); print $5}')

if [ "$usage" -ge "$threshold" ]; then
  echo "warning: root filesystem usage ${usage}%"
else
  echo "ok: root filesystem usage ${usage}%"
fi
```

### Backup File Konfigurasi

```bash
#!/usr/bin/env bash
set -euo pipefail

src="$1"
timestamp=$(date +%F-%H%M%S)
cp "$src" "${src}.${timestamp}.bak"
echo "backup dibuat: ${src}.${timestamp}.bak"
```

## Common Mistakes

- tidak mengutip variabel seperti `"$file"`
- memakai `rm` atau `cp` tanpa verifikasi path
- mengandalkan output manusia, bukan output yang lebih stabil
- lupa menangani kegagalan command
- script berjalan manual tetapi gagal saat dijalankan lewat cron karena environment berbeda

## Kapan Beralih ke Python

Pertimbangkan Python jika:

- parsing JSON atau YAML
- butuh struktur data yang lebih rapi
- logika mulai panjang
- perlu error handling lebih kuat
- script akan dipelihara lama
