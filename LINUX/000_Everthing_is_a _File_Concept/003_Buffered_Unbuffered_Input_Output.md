# Buffered vs Unbuffered Input/Output

## Unbuffered I/O

**Unbuffered I/O** adalah mekanisme input/output di mana data ditransfer langsung antara *I/O device* dan program, tanpa perantara buffer.

### Ciri

- Data ditangani langsung oleh perangkat I/O dan program  

- Cocok untuk kebutuhan *real-time data*  

- Memberikan kontrol penuh terhadap data yang masuk/keluar  

- Tidak ada penundaan dari sistem buffer  

### Contoh
- Membaca data langsung dari keyboard  

- Membaca data dari perangkat mouse

    ```bash
    sudo cat /dev/input/mice
    ```
## Buffered I/O

**Buffered I/O** adalah mekanisme input/output yang menggunakan area penyimpanan sementara (*buffer*) untuk menahan data sebelum diterima oleh program atau dikirim ke perangkat I/O.

### Ciri

- Memanfaatkan buffer (memory sementara)  

- Efisien untuk operasi I/O dalam jumlah besar  

- Mengurangi jumlah *system call*  

- Data dikirim/dibaca dalam block

### Contoh

- Membaca file dari disk  

- Menulis data ke disk dalam bentuk block
