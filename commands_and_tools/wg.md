# `wg`

**Pengertian**

`wg` mengelola WireGuard interface configuration seperti private key, peer, endpoint, allowed IPs, dan persistent keepalive.

**Syntax**

```bash
wg [COMMAND] [OPTIONS]
```

**Command umum**

```bash
wg genkey
wg pubkey
sudo wg show
sudo wg setconf wg0 /etc/wireguard/wg0.conf
sudo wg set wg0 peer <public-key> allowed-ips 10.0.0.2/32
```

**Catatan sysadmin/security**

Private key harus disimpan ketat. `AllowedIPs` mempengaruhi routing dan peer identity; salah konfigurasi bisa membuat traffic masuk/keluar tunnel tidak sesuai niat. `wg setconf` memakai format konfigurasi low-level `wg`; untuk file `wg-quick` yang berisi `Address`, `DNS`, atau `PostUp`, gunakan `wg-quick`.
