# /proc

Digunakan untuk **inspect sistem** secara real-time.  
Berisi file virtual yang merepresentasikan status kernel, hardware, dan proses.

## 📁 Contoh File Penting

| File | Keterangan |
|:--|:--|
| `/proc/cpuinfo` | Informasi detail CPU (model, core, cache, vendor). |
| `/proc/meminfo` | Statistik penggunaan dan kapasitas memori. |
| `/proc/version` | Versi kernel Linux dan info compiler yang digunakan. |
| `/proc/uptime` | Lama sistem berjalan (waktu aktif sejak boot). |
| `/proc/loadavg` | Rata-rata beban sistem (load average 1, 5, dan 15 menit terakhir). |

**Notes**

Direktori `/proc` bersifat **virtual filesystem (procfs)**, datanya tidak disimpan di disk, melainkan dihasilkan langsung oleh kernel saat diakses.