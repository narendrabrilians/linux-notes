# `ip`

**Pengertian**

`ip` menampilkan dan mengubah address, link, route, neighbor table, tunnel, network namespace, dan object networking Linux lain. Tool ini adalah pengganti modern untuk banyak command lama seperti `ifconfig`, `route`, dan `arp`.

Perubahan yang dilakukan dengan `ip` biasanya runtime. Agar persistent setelah reboot, simpan konfigurasi lewat NetworkManager, systemd-networkd, netplan, atau mekanisme distro yang dipakai.

**Syntax**

```bash
ip [OPTIONS] OBJECT COMMAND
```

**Object penting**

- `addr`: IP address.
- `link`: network interface.
- `route`: routing table.
- `neigh`: ARP/NDISC neighbor table.
- `netns`: network namespace.

**Command umum**

```bash
ip addr
ip -br addr
ip link
ip route
ip neigh
sudo ip link set eth0 up
sudo ip addr add 192.168.1.10/24 dev eth0
ip route get 8.8.8.8
ip -s link show eth0
```

**Catatan sysadmin/security**

Perubahan dengan `ip` biasanya runtime dan hilang setelah reboot kecuali disimpan lewat NetworkManager, systemd-networkd, atau config distro.

**Workflow troubleshooting**

```bash
ip -br addr
ip link
ip route
ip route get <target-ip>
ip neigh
```

Interpretasi cepat:

- interface `DOWN`: link/config belum aktif.
- tidak ada default route: host tidak tahu gateway keluar subnet.
- neighbor incomplete/failed: masalah ARP/NDISC atau L2.
- route salah: traffic keluar lewat interface/gateway yang tidak sesuai.

**Common mistakes**

- mengubah IP runtime lalu hilang setelah reboot
- salah interface name pada server dengan predictable network interface names
- lupa cek policy routing atau multiple routing table
- mengira DNS problem sebagai IP routing problem
