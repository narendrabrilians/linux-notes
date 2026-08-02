# `grep`

**Pengertian**

`grep` mencari line yang match pattern pada file atau stream. Tool ini penting untuk log analysis, config review, incident triage, dan filtering output command. Pattern default adalah Basic Regular Expression pada GNU grep, kecuali kamu memilih mode lain seperti fixed string atau extended regex.

Untuk pencarian literal seperti IP address, path, atau string yang mengandung titik, gunakan `-F` agar karakter regex tidak ditafsirkan khusus.

**Syntax**

```bash
grep [OPTION]... PATTERN [FILE]...
```

**Opsi penting**

- `-i`: case-insensitive.
- `-n`: tampilkan line number.
- `-v`: invert match.
- `-r`: recursive search.
- `-F`: fixed string, bukan regex.
- `-E`: extended regex.
- `-w`: match whole word.
- `-A`, `-B`, `-C`: tampilkan context line.
- `-l`: tampilkan nama file yang match.
- `-c`: hitung jumlah matching line.
- `--exclude-dir`: skip directory tertentu.

**Command umum**

```bash
grep "root" /etc/passwd
grep -in "error" app.log
grep -r "PermitRootLogin" /etc/ssh
grep -F "literal.string" file.txt
journalctl -u sshd | grep -i "failed password"
grep -RIn --exclude-dir=.git "password" .
grep -E "error|failed|denied" app.log
```

**Catatan sysadmin/security**

Quote pattern agar shell tidak melakukan expansion. Gunakan `-F` untuk string literal seperti IP, domain, atau path yang mengandung karakter regex. Untuk directory besar, pertimbangkan `rg` jika tersedia.

**Exit status**

- `0`: ada match.
- `1`: tidak ada match.
- `2`: error terjadi.

Exit status ini berguna di script:

```bash
if grep -q "PermitRootLogin no" /etc/ssh/sshd_config; then
  echo "root login disabled"
fi
```

**Common mistakes**

- lupa quote pattern
- memakai regex saat butuh fixed string
- menganggap exit code `1` selalu error fatal
- recursive grep ke directory besar tanpa exclude
