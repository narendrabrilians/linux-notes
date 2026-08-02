# Git, Monitoring, and Operations

## Tujuan Belajar

Cakupan: Git workflow dasar untuk admin, monitoring concepts, SLI/SLO/SLA, alerting, dan operational review.

List pembahasan:

- Git untuk konfigurasi dan dokumentasi
- branch, commit, diff, review, dan rollback
- metrics, logs, traces, dan events
- SLI, SLO, SLA
- alerting yang actionable
- post-incident review

## Git untuk Admin Linux

Git adalah distributed version control system. Untuk admin Linux, Git berguna untuk:

- menyimpan konfigurasi
- melacak perubahan script
- review perubahan sebelum deploy
- rollback file konfigurasi
- dokumentasi perubahan operasional
- kolaborasi dalam repository

Command dasar:

```bash
git status
git diff
git add file
git commit -m "Update nginx config"
git log --oneline
git branch
git switch -c change-name
git pull
git push
```

Jangan commit secret seperti password, token, private key, atau file `.env` berisi credential.

## Git Workflow Aman

Workflow sederhana:

1. buat branch
2. ubah file
3. cek `git diff`
4. commit perubahan kecil dan jelas
5. push branch
6. review
7. merge

Untuk file konfigurasi server, simpan template dan dokumentasi di Git. Jangan jadikan Git sebagai satu-satunya backup runtime state.

## Monitoring Concepts

Monitoring mengumpulkan sinyal tentang kondisi sistem dan service.

Sinyal umum:

- metrics: angka time-series seperti CPU, memory, latency, request rate.
- logs: event text/structured dari system dan aplikasi.
- traces: perjalanan request melewati beberapa service.
- events: perubahan state penting seperti deploy, restart, failover.

Linux host monitoring biasanya melihat:

- CPU usage dan load average
- memory available dan swap
- disk usage dan inode
- disk I/O latency
- network errors/drops
- service status
- log error rate
- certificate expiry

## SLI, SLO, dan SLA

SLI adalah Service Level Indicator: ukuran kuantitatif perilaku service.

Contoh SLI:

- request latency
- error rate
- availability
- throughput
- freshness data

SLO adalah Service Level Objective: target internal untuk SLI.

Contoh:

```text
99.9% request sukses dalam 30 hari
p95 latency di bawah 300 ms
```

SLA adalah Service Level Agreement: komitmen eksplisit ke pihak lain, sering punya konsekuensi bisnis atau kontrak.

Jangan membuat alert hanya karena metric terlihat menarik. Alert harus berkaitan dengan user impact atau risiko operasional yang perlu aksi.

## Alerting

Alert yang baik harus actionable.

Prinsip:

- alert pada symptom, bukan semua possible cause
- beri threshold dan durasi yang mengurangi noise
- sertakan severity
- sertakan runbook atau petunjuk investigasi
- hindari alert yang tidak punya aksi jelas
- monitor sistem monitoring itu sendiri

Contoh konsep Prometheus:

```yaml
groups:
  - name: host
    rules:
      - alert: InstanceDown
        expr: up == 0
        for: 5m
        labels:
          severity: page
        annotations:
          summary: "Instance {{ $labels.instance }} down"
```

Gunakan `for` agar alert tidak langsung firing saat blip singkat.

## Operational Review

Setelah incident, lakukan review tanpa fokus menyalahkan individu.

Yang dicatat:

- timeline kejadian
- impact
- root cause atau contributing factors
- detection gap
- response gap
- apa yang berjalan baik
- action items yang spesifik

Action item yang baik:

- punya owner
- punya deadline
- bisa diverifikasi
- mengurangi risiko kejadian serupa

## Common Mistakes

- commit secret ke Git
- commit terlalu besar sehingga susah review
- alert terlalu banyak dan tidak actionable
- hanya memonitor host, bukan user-facing symptom
- tidak punya runbook untuk alert penting
- tidak menguji restore/rollback
- post-incident review berubah jadi blame session

## Referensi

- Git official documentation: https://git-scm.com/doc
- Pro Git book: https://git-scm.com/book/en/v2
- Google SRE Book, Service Level Objectives: https://sre.google/sre-book/service-level-objectives/
- Prometheus alerting rules: https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/
- Prometheus alerting practices: https://prometheus.io/docs/practices/alerting/

