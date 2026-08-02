# `nmcli`

**Pengertian**

`nmcli` mengelola NetworkManager dari command line.

**Syntax**

```bash
nmcli [OPTIONS] OBJECT COMMAND
```

**Command umum**

```bash
nmcli device status
nmcli connection show
nmcli connection show "Wired connection 1"
sudo nmcli connection up "Wired connection 1"
sudo nmcli connection modify "Wired connection 1" ipv4.addresses 192.168.1.10/24
```

**Catatan sysadmin/security**

Perubahan via `nmcli connection modify` mempengaruhi connection profile. Hati-hati pada server remote agar tidak memutus akses manajemen.

