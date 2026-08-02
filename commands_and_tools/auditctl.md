# `auditctl`

**Pengertian**

`auditctl` mengelola Linux audit rules runtime untuk auditd. Audit rules bisa merekam event penting seperti perubahan file sensitif, syscall tertentu, login, privilege escalation, dan perubahan identity.

Rule yang dibuat dengan `auditctl` umumnya runtime. Untuk rule persistent, gunakan konfigurasi audit rules distro, biasanya di `/etc/audit/rules.d/`.

**Syntax**

```bash
auditctl [OPTION]...
```

**Command umum**

```bash
sudo auditctl -s
sudo auditctl -l
sudo auditctl -w /etc/passwd -p wa -k identity-change
sudo auditctl -D
sudo auditctl -w /etc/sudoers -p wa -k sudoers-change
sudo auditctl -a always,exit -F arch=b64 -S execve -k exec-monitor
```

**Catatan sysadmin/security**

Rule dari `auditctl` biasanya runtime. Untuk persistence, simpan lewat mekanisme rules distro, misalnya `/etc/audit/rules.d/`, lalu reload sesuai tooling auditd.

**Permission watch**

```bash
sudo auditctl -w /etc/passwd -p wa -k identity-change
```

Arti permission:

- `r`: read
- `w`: write
- `x`: execute
- `a`: attribute change

**Common mistakes**

- membuat rule terlalu luas sehingga audit log banjir
- lupa memberi key (`-k`) sehingga event sulit dicari
- mengira runtime rule akan bertahan setelah reboot
- tidak memonitor kapasitas `/var/log/audit`
