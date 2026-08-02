# `cryptsetup`

**Pengertian**

`cryptsetup` mengelola Linux disk encryption seperti dm-crypt dan LUKS. LUKS menyimpan metadata/header dan mendukung beberapa key slot.

**Syntax**

```bash
cryptsetup [OPTION] ACTION DEVICE
```

**Command umum**

```bash
sudo cryptsetup luksFormat /dev/sdb1
sudo cryptsetup open /dev/sdb1 secure_data
sudo cryptsetup status secure_data
sudo cryptsetup close secure_data
sudo cryptsetup luksHeaderBackup /dev/sdb1 --header-backup-file luks-header.img
```

**Catatan sysadmin/security**

Jaga passphrase, key file, dan header backup. Jika LUKS header rusak tanpa backup header, data bisa tidak bisa dipulihkan walaupun passphrase benar.

