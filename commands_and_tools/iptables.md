# `iptables`

**Pengertian**

`iptables` mengelola packet filtering rules legacy/netfilter. Masih banyak ditemui pada sistem lama, dokumentasi lama, appliance, atau compatibility layer di atas nftables.

Iptables bekerja dengan table, chain, rule, match, dan target. Rule order sangat penting karena packet dievaluasi berurutan.

**Syntax**

```bash
iptables [OPTION]... CHAIN RULE
```

**Command umum**

```bash
sudo iptables -L -n -v
sudo iptables -S
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT
sudo iptables -A INPUT -m conntrack --ctstate ESTABLISHED,RELATED -j ACCEPT
sudo iptables -I INPUT 1 -p tcp --dport 22 -j ACCEPT
sudo iptables-save
```

**Catatan sysadmin/security**

Rule order sangat penting. Banyak distro modern memakai `iptables-nft` compatibility. Cek backend dan persistence mechanism sebelum perubahan produksi.

**Konsep penting**

- `INPUT`: traffic menuju host lokal.
- `OUTPUT`: traffic keluar dari host lokal.
- `FORWARD`: traffic yang diroute melewati host.
- `ACCEPT`: izinkan packet.
- `DROP`: drop tanpa response.
- `REJECT`: tolak dengan response.

**Common mistakes**

- append rule setelah DROP final sehingga tidak pernah match
- flush rules remote tanpa allow SSH lebih dulu
- lupa save rules agar persistent
- mencampur iptables legacy dan nft backend tanpa sadar
