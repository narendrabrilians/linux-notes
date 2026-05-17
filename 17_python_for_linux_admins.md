# Python for Linux Admins

## Tujuan Belajar

Chapter ini mengenalkan Python sebagai alat automation untuk admin Linux.

Tujuannya:

- memahami kapan Python lebih cocok daripada shell
- memakai standard library untuk task admin umum
- menulis script kecil yang lebih maintainable

## Kapan Python Lebih Cocok

Gunakan Python saat:

- parsing JSON
- membaca banyak file dengan logic bercabang
- mengolah data yang lebih terstruktur
- butuh argument parsing yang lebih rapi
- script mulai terlalu rumit untuk Bash

## Menjalankan Python

Melihat versi:

```bash
python3 --version
```

Menjalankan script:

```bash
python3 script.py
```

Shebang:

```python
#!/usr/bin/env python3
```

## Virtual Environment

Untuk project Python yang lebih serius, gunakan virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install --upgrade pip
```

Ini membantu memisahkan dependency per project.

## Script Dasar

```python
#!/usr/bin/env python3

print("Hello from Python")
```

## Membaca Argument

Gunakan `argparse`:

```python
#!/usr/bin/env python3

import argparse

parser = argparse.ArgumentParser()
parser.add_argument("path")
args = parser.parse_args()

print(f"Path: {args.path}")
```

## Menjalankan Command Sistem

Gunakan `subprocess`, bukan `os.system`:

```python
#!/usr/bin/env python3

import subprocess

result = subprocess.run(
    ["ip", "a"],
    capture_output=True,
    text=True,
    check=True,
)

print(result.stdout)
```

Keuntungan:

- lebih aman
- lebih mudah cek exit code
- output bisa diproses lebih lanjut

## Membaca File

```python
#!/usr/bin/env python3

from pathlib import Path

data = Path("/etc/hostname").read_text()
print(data)
```

`pathlib` membuat operasi file lebih rapi dibanding string path biasa.

## Parsing JSON

```python
#!/usr/bin/env python3

import json
from pathlib import Path

content = Path("data.json").read_text()
obj = json.loads(content)
print(obj)
```

Ini sering berguna untuk:

- API output
- config file
- automation workflow

## Contoh Praktik

### Cek Service dengan `systemctl`

```python
#!/usr/bin/env python3

import subprocess
import sys

service = sys.argv[1]

result = subprocess.run(
    ["systemctl", "is-active", service],
    capture_output=True,
    text=True,
)

status = result.stdout.strip()

if status == "active":
    print(f"{service}: active")
else:
    print(f"{service}: {status}")
    sys.exit(1)
```

### Membaca Semua File Log Tertentu

```python
#!/usr/bin/env python3

from pathlib import Path

for path in Path("/var/log").glob("*.log"):
    print(path)
```

## Logging

Gunakan module `logging` untuk script yang lebih serius:

```python
#!/usr/bin/env python3

import logging

logging.basicConfig(level=logging.INFO)
logging.info("script started")
```

Ini lebih baik daripada terlalu banyak `print()` untuk automation yang akan dipelihara.

## Error Handling

```python
#!/usr/bin/env python3

try:
    with open("/path/yang/mungkin/tidak/ada") as f:
        print(f.read())
except FileNotFoundError:
    print("file tidak ditemukan")
```

## Common Mistakes

- memakai `shell=True` tanpa alasan kuat
- hardcode path dan hostname tanpa parameter
- tidak menangani exception
- mencampur logic dan output terlalu berantakan
- menginstal dependency global sembarangan di server

## Kapan Bash Masih Lebih Baik

Bash tetap cocok jika:

- task sangat pendek
- hanya chaining beberapa command
- tidak perlu parsing data kompleks
- script dipakai cepat untuk satu kebutuhan kecil
