# `sudo`

**Pengertian**

`sudo` menjalankan command sebagai user lain, biasanya root, berdasarkan policy sudoers. Tool ini memberi privilege escalation yang bisa diaudit dan dibatasi per user, group, host, command, atau run-as user.

`sudo` lebih cocok untuk administrasi harian dibanding login root langsung karena command bisa dilog dan privilege bisa dibuat lebih granular.

**Syntax**

```bash
sudo [OPTION]... COMMAND
```

**Opsi penting**

- `-l`: list privilege user.
- `-u USER`: jalankan sebagai user tertentu.
- `-i`: login shell sebagai target user.
- `-k`: invalidate cached credentials.

**Command umum**

```bash
sudo systemctl restart nginx
sudo -l
sudo -u postgres psql
sudo -i
sudo -k
sudo visudo
```

**Catatan sysadmin/security**

Edit sudoers dengan `visudo` agar syntax divalidasi. Berikan privilege minimum yang dibutuhkan, bukan akses root penuh jika tidak perlu.

Lokasi umum:

- `/etc/sudoers`
- `/etc/sudoers.d/`

Contoh rule sederhana:

```text
%admins ALL=(ALL) ALL
deploy ALL=(root) NOPASSWD: /bin/systemctl restart app.service
```

**Catatan keamanan**

`NOPASSWD` harus sangat selektif. Command yang tampak sempit bisa tetap berbahaya jika command tersebut bisa membuka shell, menulis file arbitrary, load plugin, atau membaca secret.

**Common mistakes**

- memberi `ALL=(ALL) NOPASSWD: ALL` untuk convenience
- edit sudoers tanpa `visudo`
- tidak mengecek `sudo -l` dari perspektif user terkait
- lupa bahwa environment sudo biasanya dibersihkan
