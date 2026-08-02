# `chown`

**Pengertian**

`chown` mengubah owner dan group file atau directory. Tool ini penting untuk service account, web root, application data, shared directory, dan recovery permission. Ownership menentukan siapa yang dianggap owner oleh DAC permission Linux.

`chown` biasanya membutuhkan privilege root. User biasa umumnya tidak boleh memindahkan ownership file ke user lain.

**Syntax**

```bash
chown [OPTION]... [OWNER][:[GROUP]] FILE...
```

**Opsi penting**

- `-R`: recursive.
- `-h`: ubah symlink itu sendiri jika didukung.
- `--from=OWNER:GROUP`: ubah hanya jika owner/group saat ini cocok.

**Command umum**

```bash
sudo chown app:app /opt/app
sudo chown -R app:app /opt/app/data
sudo chown root:root /etc/sudoers.d/admins
sudo chown :www-data app.log
```

**Catatan sysadmin/security**

`chown -R` bisa merusak permission luas jika path salah. Untuk service, pastikan owner sesuai user yang menjalankan process, bukan sekadar membuat error hilang.

Cek user service:

```bash
systemctl cat app.service
ps -o user,group,cmd -p <PID>
```

Untuk path web/application, pisahkan ownership code dan writable data. Code sebaiknya tidak writable oleh process runtime jika tidak perlu.

**Common mistakes**

- menjalankan `chown -R` dari path yang salah
- menjadikan semua file milik web server user
- lupa group ownership untuk shared access
- tidak mengecek SELinux context setelah copy/move file
