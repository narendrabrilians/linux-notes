# `rg`

**Pengertian**

`rg` atau ripgrep adalah recursive search tool yang cepat. Secara default ia menghormati `.gitignore` dan skip hidden/binary file.

**Syntax**

```bash
rg [OPTION]... PATTERN [PATH]...
```

**Opsi penting**

- `-n`: line number.
- `-i`: case-insensitive.
- `-F`: fixed string.
- `--hidden`: include hidden files.
- `--no-ignore`: abaikan ignore file.
- `-g GLOB`: include/exclude glob.

**Command umum**

```bash
rg "TODO"
rg -n "PermitRootLogin" /etc/ssh
rg -F "literal.string" .
rg --hidden --no-ignore "password" .
rg -g "*.conf" "listen"
```

**Catatan sysadmin/security**

Karena default-nya skip beberapa file, gunakan `--hidden --no-ignore` saat audit security yang memang harus menyapu seluruh tree.

