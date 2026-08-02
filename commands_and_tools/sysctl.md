# `sysctl`

**Pengertian**

`sysctl` membaca dan mengubah kernel runtime parameters yang diekspos melalui `/proc/sys`. Parameter ini dapat mempengaruhi networking, filesystem, memory, kernel behavior, dan security hardening.

**Syntax**

```bash
sysctl [OPTION]... [VARIABLE[=VALUE]]
```

**Command umum**

```bash
sysctl kernel.hostname
sysctl net.ipv4.ip_forward
sudo sysctl -w net.ipv4.ip_forward=1
sudo sysctl --system
```

**Catatan sysadmin/security**

Perubahan `sysctl -w` bersifat runtime. Untuk persistent config, gunakan `/etc/sysctl.conf` atau `/etc/sysctl.d/*.conf`. Baca dokumentasi kernel/distro sebelum mengubah parameter yang tidak dipahami.

