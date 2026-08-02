# `nft`

**Pengertian**

`nft` mengelola nftables, packet filtering framework modern di Linux. Nftables menggantikan banyak fungsi iptables/ip6tables/ebtables/arptables dengan ruleset yang lebih konsisten.

Ruleset nftables terdiri dari table, chain, rule, set, dan hook. Banyak frontend firewall modern memakai nftables sebagai backend.

**Syntax**

```bash
nft [OPTIONS] COMMAND
```

**Command umum**

```bash
sudo nft list ruleset
sudo nft list tables
sudo nft add table inet filter
sudo nft add chain inet filter input '{ type filter hook input priority 0; policy drop; }'
sudo nft list ruleset -a
```

**Catatan sysadmin/security**

Pada banyak distro modern, backend firewall bisa nftables walau command frontend berbeda. Hindari mencampur manual `nft` rules dengan frontend seperti firewalld tanpa memahami ownership ruleset.

**Konsep penting**

- `table`: container rules.
- `chain`: kumpulan rule dengan hook tertentu.
- `rule`: kondisi dan action.
- `set`: kumpulan value seperti IP/port untuk rule efisien.
- `handle`: identifier rule untuk delete/replace.

**Common mistakes**

- flush ruleset di server remote tanpa console fallback
- mencampur firewalld dan manual nft rules
- lupa persistence ruleset
- salah family `ip`, `ip6`, atau `inet`
