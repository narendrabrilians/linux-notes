# `ausearch`

**Pengertian**

`ausearch` mencari event pada audit log Linux. Tool ini membaca audit event dan bisa memfilter berdasarkan key, user, syscall, executable, message type, waktu, dan identifier lain.

`ausearch` berbeda dari `grep` biasa karena memahami struktur audit record. Satu event audit bisa terdiri dari beberapa record yang saling terkait.

**Syntax**

```bash
ausearch [OPTION]...
```

**Command umum**

```bash
sudo ausearch -k identity-change
sudo ausearch -m USER_LOGIN
sudo ausearch -ua 1000
sudo ausearch -ts today
sudo ausearch -k sudoers-change -i
sudo ausearch -m SYSCALL -ts recent
```

**Catatan sysadmin/security**

Gunakan key (`-k`) pada audit rule agar pencarian event lebih mudah. Korelasikan audit event dengan timestamp, UID, executable, syscall, current working directory, dan terminal/session.

Opsi `-i` mengubah beberapa nilai numerik menjadi format yang lebih mudah dibaca.

**Workflow audit file sensitif**

```bash
sudo auditctl -w /etc/passwd -p wa -k identity-change
sudo ausearch -k identity-change -i
```

**Common mistakes**

- mencari hanya dengan `grep` dan melewatkan record terkait
- lupa bahwa UID asli dan effective UID bisa berbeda setelah sudo
- tidak menyimpan audit log secara terpusat pada sistem kritikal
- tidak mengatur retention audit log
