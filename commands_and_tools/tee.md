# `tee`

**Pengertian**

`tee` membaca stdin lalu menulis ke stdout dan file sekaligus.

**Syntax**

```bash
tee [OPTION]... [FILE]...
```

**Opsi penting**

- `-a`: append, bukan overwrite.
- `-i`: ignore interrupt signal.

**Command umum**

```bash
command | tee output.log
command | tee -a output.log
journalctl -u nginx | tee nginx-journal.txt
echo "value" | sudo tee /etc/app.conf
```

**Catatan sysadmin/security**

`sudo echo "x" > /root/file` gagal karena redirection dilakukan shell sebelum sudo. Gunakan `echo "x" | sudo tee /root/file`.

