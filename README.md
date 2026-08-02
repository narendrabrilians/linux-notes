# Linux Notes

![Linux Notes](linux-notes.jpeg)

Catatan dan dokumentasi Linux untuk belajar dari dasar sampai administrasi sistem.

Topik utama:

- command line dan command reference di `commands_and_tools/`
- filesystem dan file concepts
- user, permission, dan process
- package management dan systemd
- storage, mount, dan `LVM`
- network, `SSH`, firewall, dan `SELinux`
- scripting, automation, container, logging, dan troubleshooting

## Struktur

- [`commands_and_tools/`](commands_and_tools/README.md): referensi command per file, misalnya `rm.md`, `mv.md`, `grep.md`, `nmap.md`.
- [`01_file_concepts.md`](01_file_concepts.md): file, inode, file descriptor, device files, virtual filesystem, dan FHS.
- [`02_user_managements.md`](02_user_managements.md): user, group, permission, sudo, ownership, dan special permission bits.
- [`03_process_and_signals.md`](03_process_and_signals.md): process, PID, state, priority, signal, dan load average.
- [`04_job_control.md`](04_job_control.md): foreground/background job, suspend, resume, `nohup`, `disown`, `tmux`, dan `screen`.
- [`05_package_managements.md`](05_package_managements.md): package manager, repository, update/upgrade, package state, dan integrity.
- [`06_system_boot_process_and_systemd.md`](06_system_boot_process_and_systemd.md): boot process, systemd unit, target, journal, service, dan timer.
- [`07_mounts_and_volumes.md`](07_mounts_and_volumes.md): filesystem, mount, `fstab`, UUID, `fsck`, dan disk usage.
- [`08_lvm.md`](08_lvm.md): PV, VG, LV, extend/reduce, snapshot, dan troubleshooting LVM.
- [`09_cronjobs.md`](09_cronjobs.md): cron format, environment, logging, overlap prevention, dan systemd timer comparison.
- [`10_network.md`](10_network.md): interface, IP, route, DNS, socket, NetworkManager, dan troubleshooting network.
- [`11_ssh.md`](11_ssh.md): SSH client/server, key auth, hardening, known hosts, SCP/SFTP, forwarding, dan agent.
- [`12_firewalls.md`](12_firewalls.md): firewalld, iptables, nftables, zones, service/port rules, forwarding, dan troubleshooting.
- [`13_selinux.md`](13_selinux.md): SELinux mode, context, labeling, boolean, port management, audit, dan denial workflow.
- [`14_troubleshooting_playbooks.md`](14_troubleshooting_playbooks.md): playbook troubleshooting host Linux berdasarkan gejala dan area.
- [`15_shell_scripting.md`](15_shell_scripting.md): Bash scripting, exit code, parameter, conditional, loop, function, dan safer defaults.
- [`16_python_for_linux_admins.md`](16_python_for_linux_admins.md): Python untuk automation admin Linux.
- [`17_identity_and_authentication.md`](17_identity_and_authentication.md): PAM, LDAP, Kerberos, SSSD, NSS, password policy, dan MFA.
- [`18_automation_and_ansible.md`](18_automation_and_ansible.md): automation concept, Ansible inventory, playbook, module, dan workflow.
- [`19_containers_and_virtualization.md`](19_containers_and_virtualization.md): VM, container, namespaces, cgroups, storage, network, dan security.
- [`20_logging_and_auditing.md`](20_logging_and_auditing.md): systemd journal, log files, login review, auditd, retention, dan investigation workflow.
- [`21_access_control_and_hardening.md`](21_access_control_and_hardening.md): ACL, file attributes, `sysctl`, AppArmor, dan baseline hardening.
- [`22_backup_raid_and_encryption.md`](22_backup_raid_and_encryption.md): backup/restore, RAID/mdadm, LUKS, dan WireGuard.
- [`23_git_monitoring_and_operations.md`](23_git_monitoring_and_operations.md): Git workflow, monitoring concepts, SLI/SLO/SLA, alerting, dan operational review.

## Referensi Utama

- Linux man-pages: https://man7.org/linux/man-pages/
- Filesystem Hierarchy Standard: https://refspecs.linuxfoundation.org/FHS_3.0/fhs/index.html
- systemd manual: https://www.freedesktop.org/software/systemd/man/
- OpenSSH manual: https://man.openbsd.org/ssh
- SELinux documentation: https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/
- Ansible documentation: https://docs.ansible.com/
- Nmap Reference Guide: https://nmap.org/book/man.html
- GNU Coreutils manual: https://www.gnu.org/software/coreutils/manual/coreutils.html
- Linux kernel documentation: https://www.kernel.org/doc/html/latest/
- cryptsetup/LUKS documentation: https://gitlab.com/cryptsetup/cryptsetup/-/blob/main/FAQ.md
- WireGuard documentation: https://www.wireguard.com/quickstart/
- Docker documentation: https://docs.docker.com/
- Git documentation: https://git-scm.com/doc
- Google SRE Book: https://sre.google/sre-book/service-level-objectives/
- Prometheus documentation: https://prometheus.io/docs/
- CIS Benchmarks: https://www.cisecurity.org/cis-benchmarks
