# Commands and Tools

Folder ini berisi command reference praktis untuk Linux.

Format tiap file:

- pengertian singkat
- syntax dasar
- opsi penting
- command yang sering dipakai
- catatan sysadmin/security

Referensi validasi utama:

- GNU Coreutils manual: https://www.gnu.org/software/coreutils/manual/coreutils.html
- GNU Grep manual: https://www.gnu.org/software/grep/manual/grep.html
- Linux man-pages project: https://man7.org/linux/man-pages/
- Nmap Reference Guide: https://nmap.org/book/man.html
- OpenSSH manual pages: https://man.openbsd.org/ssh
- Linux kernel documentation: https://www.kernel.org/doc/html/latest/
- cryptsetup/LUKS documentation: https://gitlab.com/cryptsetup/cryptsetup/-/blob/main/FAQ.md
- WireGuard documentation: https://www.wireguard.com/quickstart/
- Docker documentation: https://docs.docker.com/
- Podman documentation: https://docs.podman.io/
- Git documentation: https://git-scm.com/doc
- Ubuntu AppArmor documentation: https://documentation.ubuntu.com/server/how-to/security/apparmor/

## Shell Basics

**Absolute path**

Absolute path dimulai dari root filesystem `/`.

```text
/etc/ssh/sshd_config
/var/log/syslog
```

Absolute path lebih aman untuk script, cron, systemd unit, dan automation karena tidak bergantung pada current working directory.

**Relative path**

Relative path dihitung dari current working directory.

```text
./script.sh
../logs/app.log
```

Relative path nyaman untuk kerja interaktif, tetapi rawan salah konteks saat dipakai di script.

**Quoting**

Quote menjaga shell agar argument yang berisi whitespace atau special character tidak dipecah sembarangan.

```bash
grep "failed password" /var/log/auth.log
rm -- "./file with space.txt"
cp -- "$src" "$dst"
```

**Globbing**

Globbing adalah expansion pattern oleh shell sebelum command dijalankan.

```bash
ls *.log
mv *.jpg images/
```

Pattern umum:

- `*` cocok banyak karakter
- `?` cocok satu karakter
- `[0-9]` cocok range digit

Untuk command destruktif, verifikasi dulu dengan `printf '%s\n' pattern` atau `ls -ld -- pattern`.

**Redirection**

Redirection mengalihkan stream input/output.

```bash
command > output.log
command >> output.log
command 2> error.log
command > output.log 2>&1
command > /dev/null 2>&1
```

File descriptor penting:

- `0` adalah stdin
- `1` adalah stdout
- `2` adalah stderr

**Pipe**

Pipe mengirim stdout command kiri menjadi stdin command kanan.

```bash
journalctl -u sshd | grep -i failed
ps aux | sort -k3 -nr | head
```

**Exit code**

Exit code adalah status selesai command terakhir.

```bash
echo $?
```

Aturan umum:

- `0` berarti sukses
- non-zero berarti gagal atau kondisi khusus

**Command chaining**

```bash
cmd1 ; cmd2
cmd1 && cmd2
cmd1 || cmd2
```

Arti:

- `;` menjalankan command berikutnya tanpa peduli hasil sebelumnya
- `&&` menjalankan command berikutnya hanya jika sebelumnya sukses
- `||` menjalankan command berikutnya hanya jika sebelumnya gagal

## Index

File and directory:

- [`pwd`](pwd.md)
- [`cd`](cd.md)
- [`ls`](ls.md)
- [`touch`](touch.md)
- [`mkdir`](mkdir.md)
- [`cp`](cp.md)
- [`mv`](mv.md)
- [`rm`](rm.md)
- [`rmdir`](rmdir.md)
- [`ln`](ln.md)
- [`stat`](stat.md)
- [`file`](file.md)
- [`find`](find.md)

Text processing:

- [`cat`](cat.md)
- [`less`](less.md)
- [`head`](head.md)
- [`tail`](tail.md)
- [`grep`](grep.md)
- [`rg`](rg.md)
- [`awk`](awk.md)
- [`sed`](sed.md)
- [`sort`](sort.md)
- [`uniq`](uniq.md)
- [`cut`](cut.md)
- [`tr`](tr.md)
- [`wc`](wc.md)
- [`tee`](tee.md)
- [`xargs`](xargs.md)
- [`jq`](jq.md)

Archive and transfer:

- [`tar`](tar.md)
- [`gzip`](gzip.md)
- [`rsync`](rsync.md)
- [`curl`](curl.md)
- [`wget`](wget.md)
- [`scp`](scp.md)
- [`sftp`](sftp.md)
- [`sha256sum`](sha256sum.md)
- [`gpg`](gpg.md)
- [`openssl`](openssl.md)

Package management:

- [`apt`](apt.md)
- [`dnf`](dnf.md)
- [`dpkg`](dpkg.md)
- [`rpm`](rpm.md)

Permission, identity, and access:

- [`getent`](getent.md)
- [`getfacl`](getfacl.md)
- [`setfacl`](setfacl.md)
- [`chmod`](chmod.md)
- [`chown`](chown.md)
- [`chattr`](chattr.md)
- [`lsattr`](lsattr.md)
- [`umask`](umask.md)
- [`id`](id.md)
- [`who`](who.md)
- [`w`](w.md)
- [`last`](last.md)
- [`passwd`](passwd.md)
- [`sudo`](sudo.md)
- [`su`](su.md)
- [`useradd`](useradd.md)
- [`usermod`](usermod.md)

Process, service, and logs:

- [`uptime`](uptime.md)
- [`free`](free.md)
- [`vmstat`](vmstat.md)
- [`iostat`](iostat.md)
- [`sar`](sar.md)
- [`htop`](htop.md)
- [`ps`](ps.md)
- [`top`](top.md)
- [`kill`](kill.md)
- [`pgrep` and `pkill`](pgrep_pkill.md)
- [`systemctl`](systemctl.md)
- [`journalctl`](journalctl.md)
- [`dmesg`](dmesg.md)
- [`lsof`](lsof.md)
- [`strace`](strace.md)
- [`crontab`](crontab.md)
- [`logrotate`](logrotate.md)
- [`auditctl`](auditctl.md)
- [`ausearch`](ausearch.md)

Storage:

- [`df`](df.md)
- [`du`](du.md)
- [`lsblk`](lsblk.md)
- [`mdadm`](mdadm.md)
- [`cryptsetup`](cryptsetup.md)
- [`mount`](mount.md)
- [`umount`](umount.md)
- [`findmnt`](findmnt.md)
- [`namei`](namei.md)

System information:

- [`uname`](uname.md)
- [`hostnamectl`](hostnamectl.md)
- [`sysctl`](sysctl.md)

Network and security:

- [`nmcli`](nmcli.md)
- [`ethtool`](ethtool.md)
- [`ip`](ip.md)
- [`ss`](ss.md)
- [`ping`](ping.md)
- [`traceroute`](traceroute.md)
- [`dig`](dig.md)
- [`nc`](nc.md)
- [`tcpdump`](tcpdump.md)
- [`nmap`](nmap.md)
- [`ssh`](ssh.md)
- [`wg`](wg.md)
- [`ufw`](ufw.md)
- [`firewall-cmd`](firewall-cmd.md)
- [`nft`](nft.md)
- [`iptables`](iptables.md)
- [`aa-status`](aa-status.md)
- [`aa-complain` and `aa-enforce`](aa-complain_aa-enforce.md)

Version control and containers:

- [`git`](git.md)
- [`docker`](docker.md)
- [`podman`](podman.md)
