# `jq`

**Pengertian**

`jq` memproses JSON dari file atau stdin. Tool ini penting untuk API response, cloud CLI output, container metadata, log structured JSON, dan automation. Dibanding `grep` atau `awk`, `jq` memahami struktur JSON sehingga lebih aman untuk field nested, array, dan value yang mengandung whitespace.

**Syntax**

```bash
jq [FILTER] [FILE]
```

**Command umum**

```bash
jq . data.json
curl -sS https://api.example.com | jq .
jq -r '.users[].name' users.json
jq '.items[] | select(.enabled == true)' data.json
jq '.metadata.labels' pod.json
jq -r '.items[] | [.name, .status] | @tsv' data.json
```

**Catatan sysadmin/security**

Gunakan `-r` untuk raw string saat output dipakai oleh script lain. Jangan parsing JSON dengan `grep`/`awk` jika struktur data bisa berubah.

**Pattern penting**

```bash
jq '.key'
jq '.items[]'
jq '.items[] | select(.status == "running")'
jq -r '.token'
jq 'keys'
```

**Common mistakes**

- lupa `-r` sehingga output masih berisi quote JSON
- tidak handle field yang null
- parsing secret lalu mencetaknya ke terminal/log
- memakai filter yang diasumsikan selalu ada pada semua object
