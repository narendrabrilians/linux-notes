# `systemctl`

**Pengertian**

`systemctl` mengontrol systemd manager dan unit seperti service, timer, socket, mount, path, dan target. Pada distro Linux modern, ini adalah command utama untuk start/stop service, enable saat boot, melihat status unit, reload daemon, dan troubleshooting service dependency.

Unit adalah objek yang dikelola systemd. Service seperti `nginx.service`, timer seperti `backup.timer`, dan mount seperti `home.mount` semuanya dikelola sebagai unit.

**Syntax**

```bash
systemctl [COMMAND] [UNIT]
```

**Command penting**

```bash
systemctl status nginx
sudo systemctl start nginx
sudo systemctl stop nginx
sudo systemctl restart nginx
sudo systemctl reload nginx
sudo systemctl enable nginx
sudo systemctl enable --now nginx
systemctl list-units --type=service
systemctl --failed
systemctl cat nginx
systemctl show nginx
systemctl list-dependencies nginx
sudo systemctl daemon-reload
```

**Catatan sysadmin/security**

Gunakan `reload` jika service mendukung reload config tanpa downtime. Jika service tidak mendukung reload, gunakan restart saat maintenance window. Setelah mengubah unit file atau drop-in override, jalankan `sudo systemctl daemon-reload`.

**Status yang sering muncul**

- `active (running)`: service berjalan.
- `inactive`: service tidak berjalan.
- `failed`: service gagal start atau exit dengan error.
- `enabled`: service akan start saat boot sesuai target.
- `disabled`: service tidak otomatis start saat boot.
- `masked`: service tidak bisa dijalankan karena diarahkan ke `/dev/null`.

**Workflow troubleshooting**

```bash
systemctl status app.service
journalctl -u app.service -b
systemctl cat app.service
systemctl list-dependencies app.service
systemctl show app.service -p User -p Group -p ExecStart -p WorkingDirectory
```

**Common mistakes**

- mengira `enable` langsung menjalankan service
- mengubah unit file tanpa `daemon-reload`
- restart service sebelum membaca log
- lupa membedakan system service dan user service
- memakai `restart` padahal `reload` cukup dan lebih minim downtime
