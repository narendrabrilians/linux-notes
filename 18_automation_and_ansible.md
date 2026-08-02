# Automation and Ansible

## Tujuan Belajar

Cakupan: dasar automation untuk admin Linux, dengan fokus pada Ansible.

Tujuannya:

- memahami kapan automation diperlukan
- mengenal prinsip idempotency
- mengenal workflow dasar Ansible

## Mengapa Automation Penting

Automation membantu saat kita perlu:

- mengelola banyak server
- menjaga konfigurasi tetap konsisten
- mengurangi human error
- mempercepat provisioning dan patching

Jika satu task harus diulang banyak kali, itu kandidat kuat untuk diotomasi.

## Konsep Penting

**Idempotency**

Task idempotent berarti:

- jika dijalankan berulang kali
- hasil akhirnya tetap sama

Contoh:

- memastikan package `nginx` terinstall
- memastikan service `sshd` aktif

Ini berbeda dari script yang selalu melakukan perubahan tanpa cek state awal.

**Inventory**

Inventory adalah daftar host yang dikelola.

Contoh sederhana:

```ini
[web]
web1 ansible_host=192.168.1.10
web2 ansible_host=192.168.1.11

[db]
db1 ansible_host=192.168.1.20
```

**Playbook**

Playbook adalah file YAML yang mendeskripsikan task automation.

## Workflow Dasar Ansible

**Cek Koneksi**

```bash
ansible all -i inventory.ini -m ping
```

**Menjalankan Command Sederhana**

```bash
ansible web -i inventory.ini -a "uptime"
```

**Install Package**

```bash
ansible web -i inventory.ini -b -m package -a "name=nginx state=present"
```

`-b` berarti become, biasanya untuk privilege escalation.

## Contoh Playbook

```yaml
- name: Ensure nginx is installed and running
  hosts: web
  become: true
  tasks:
    - name: Install nginx
      package:
        name: nginx
        state: present

    - name: Enable and start nginx
      service:
        name: nginx
        state: started
        enabled: true
```

Menjalankan:

```bash
ansible-playbook -i inventory.ini site.yml
```

## Module yang Sering Dipakai

- `package`
- `service`
- `copy`
- `template`
- `file`
- `user`
- `group`
- `lineinfile`

Module biasanya lebih aman daripada raw shell command karena lebih idempotent dan lebih mudah dibaca.

## SSH dan Automation

Ansible umumnya menggunakan SSH.

Karena itu, hal penting yang harus sehat dulu:

- DNS atau IP target
- akses jaringan
- SSH key
- privilege escalation

Jika SSH dasar bermasalah, automation level di atasnya juga akan gagal.

## Kapan Bash Cukup, Kapan Ansible Lebih Tepat

Gunakan Bash jika:

- task lokal
- target sedikit
- automation singkat

Gunakan Ansible jika:

- banyak host
- butuh state konsisten
- butuh inventory
- perlu workflow repeatable

## Common Mistakes

- memakai command shell untuk semua task padahal module tersedia
- tidak memisahkan inventory dev dan prod
- menguji playbook pertama kali langsung ke production
- tidak memahami efek `become`
- menaruh credential sembarangan

## Operational Notes

**Desired state**

Automation yang baik mendeskripsikan desired state, bukan sekadar daftar command. Contoh desired state:

- package harus installed
- service harus started dan enabled
- file config harus punya content tertentu
- user harus ada dengan group yang benar

Ini membuat playbook lebih repeatable dan lebih aman dijalankan berkali-kali.

**Check mode dan diff**

Dry-run:

```bash
ansible-playbook -i inventory.ini site.yml --check
```

Lihat perubahan file/template:

```bash
ansible-playbook -i inventory.ini site.yml --diff
```

Tidak semua module mendukung check mode sempurna, jadi tetap baca output dengan kritis.

**Handlers**

Handler berjalan hanya saat ada task yang melakukan perubahan dan memanggil `notify`.

```yaml
tasks:
  - name: Deploy nginx config
    template:
      src: nginx.conf.j2
      dest: /etc/nginx/nginx.conf
    notify: Reload nginx

handlers:
  - name: Reload nginx
    service:
      name: nginx
      state: reloaded
```

Ini mencegah service reload/restart tanpa perubahan.

**Variables dan environment**

Pisahkan variable berdasarkan environment:

- `group_vars/dev.yml`
- `group_vars/staging.yml`
- `group_vars/production.yml`

Credential jangan ditaruh plaintext di repository. Opsi umum:

- Ansible Vault
- secret store CI/CD
- external secret manager
- file lokal dengan permission ketat dan tidak masuk Git

**Rollout aman**

Untuk production, jalankan bertahap:

```bash
ansible-playbook -i production site.yml --limit web1
ansible-playbook -i production site.yml --serial 2
```

Pastikan ada rollback plan untuk perubahan package, firewall, SSH, sudoers, dan service critical.

**Common failure pattern**

- playbook tidak idempotent karena memakai `shell` untuk semua hal
- handler tidak dipakai sehingga service selalu restart
- variable production dan staging tercampur
- `become` membuat file dimiliki root padahal harus user aplikasi
- task sukses tetapi service gagal karena config tidak divalidasi sebelum reload
