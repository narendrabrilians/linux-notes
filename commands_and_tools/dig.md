# `dig`

**Pengertian**

`dig` melakukan DNS query dan menampilkan detail response. Tool ini penting untuk troubleshooting name resolution.

**Syntax**

```bash
dig [@SERVER] NAME [TYPE]
```

**Opsi penting**

- `+short`: output ringkas.
- `+trace`: telusuri delegation path.
- `@SERVER`: query DNS server tertentu.
- `-x IP`: reverse lookup.

**Command umum**

```bash
dig example.com
dig example.com A +short
dig example.com MX
dig @1.1.1.1 example.com
dig -x 8.8.8.8
dig +trace example.com
```

**Catatan sysadmin/security**

Bandingkan hasil dari resolver lokal dan public resolver untuk membedakan masalah authoritative DNS, cache, atau resolver internal.

