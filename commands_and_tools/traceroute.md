# `traceroute`

**Pengertian**

`traceroute` menampilkan hop yang dilewati packet menuju destination.

**Syntax**

```bash
traceroute [OPTION]... HOST
```

**Opsi penting**

- `-n`: jangan resolve DNS.
- `-I`: pakai ICMP Echo.
- `-T`: pakai TCP SYN.
- `-p PORT`: destination port untuk mode tertentu.

**Command umum**

```bash
traceroute example.com
traceroute -n 8.8.8.8
sudo traceroute -T -p 443 example.com
```

**Catatan sysadmin/security**

Hop yang timeout tidak selalu masalah; router bisa drop TTL-expired response. Fokus pada perubahan path dan apakah destination akhirnya tercapai.

