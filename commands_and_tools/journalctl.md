# `journalctl`

**Pengertian**

`journalctl` membaca log dari systemd journal. Journal menyimpan log kernel, service systemd, boot process, dan message dari aplikasi yang mengirim log ke journald. Tool ini penting untuk troubleshooting service gagal start, boot issue, login problem, dan incident timeline.

Log journal bisa volatile atau persistent tergantung konfigurasi. Jika persistent logging aktif, data biasanya disimpan di `/var/log/journal`.

**Syntax**

```bash
journalctl [OPTION]...
```

**Opsi penting**

- `-u UNIT`: filter by unit.
- `-b`: boot saat ini.
- `-p PRIORITY`: filter severity.
- `-f`: follow.
- `--since`, `--until`: filter waktu.
- `-xe`: detail error terbaru.

**Command umum**

```bash
journalctl -b
journalctl -u sshd -b
journalctl -u nginx --since "1 hour ago"
journalctl -p err -b
journalctl -f -u app.service
journalctl -k -b
journalctl --since "2026-07-27 10:00" --until "2026-07-27 11:00"
journalctl -o short-iso
```

**Catatan sysadmin/security**

Untuk incident review, catat rentang waktu dan gunakan filter unit/priority agar tidak tenggelam dalam noise.

**Priority umum**

- `emerg`: sistem tidak bisa dipakai.
- `alert`: perlu aksi segera.
- `crit`: kondisi kritis.
- `err`: error.
- `warning`: warning.
- `notice`: normal tetapi penting.
- `info`: informasi umum.
- `debug`: detail debugging.

**Workflow service gagal**

```bash
systemctl status app.service
journalctl -u app.service -b -p warning
journalctl -u app.service --since "30 minutes ago"
journalctl -xeu app.service
```

**Common mistakes**

- hanya membaca log terakhir dan melewatkan error pertama
- lupa filter boot dengan `-b`
- tidak menyamakan timezone saat membuat timeline incident
- menghapus journal tanpa retention policy
