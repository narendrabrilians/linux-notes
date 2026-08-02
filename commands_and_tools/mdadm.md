# `mdadm`

**Pengertian**

`mdadm` mengelola Linux software RAID atau MD devices. Tool ini dipakai untuk membuat, assemble, monitor, dan melihat detail array.

**Syntax**

```bash
mdadm [MODE] [OPTIONS] DEVICE
```

**Command umum**

```bash
cat /proc/mdstat
sudo mdadm --detail /dev/md0
sudo mdadm --assemble --scan
sudo mdadm --examine /dev/sdb1
```

**Catatan sysadmin/security**

RAID bukan backup. Sebelum operasi rebuild, replace disk, atau force assemble, pastikan status array, disk, dan backup dipahami dengan jelas.

