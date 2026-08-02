# `ethtool`

**Pengertian**

`ethtool` menampilkan dan mengubah setting network interface seperti speed, duplex, driver, offload, dan link status.

**Syntax**

```bash
ethtool [OPTIONS] DEVNAME
```

**Command umum**

```bash
sudo ethtool eth0
sudo ethtool -i eth0
sudo ethtool -S eth0
sudo ethtool -k eth0
```

**Catatan sysadmin/security**

Gunakan untuk troubleshooting link, packet drops, dan driver issue. Jangan mengubah offload/speed/duplex di production tanpa rollback path.

