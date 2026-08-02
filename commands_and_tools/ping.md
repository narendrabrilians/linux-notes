# `ping`

**Pengertian**

`ping` mengirim ICMP Echo Request untuk menguji reachability dan latency dasar.

**Syntax**

```bash
ping [OPTION]... DESTINATION
```

**Opsi penting**

- `-c N`: jumlah packet.
- `-W SEC`: timeout response.
- `-i SEC`: interval.
- `-4`, `-6`: paksa IPv4 atau IPv6.

**Command umum**

```bash
ping -c 4 127.0.0.1
ping -c 4 192.168.1.1
ping -c 4 8.8.8.8
ping -4 -c 4 example.com
```

**Catatan sysadmin/security**

Ping gagal tidak selalu berarti host down. ICMP bisa diblokir firewall, rate-limited, atau berbeda path dari TCP/UDP service.

