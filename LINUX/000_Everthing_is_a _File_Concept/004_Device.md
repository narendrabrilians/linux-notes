# Device

**Device** mengacu pada entitas fisik atau virtual yang bisa diakses melalui interface mirip *file*.

Di Linux, hampir semua hardware device direpresentasikan sebagai *file* di dalam direktori `/dev`.

## Jenis Device

- **Character Devices**

  - Ditandai dengan huruf `c` ketika dicek dengan `ls -l`

  - Transfer data dalam bentuk *character stream* (byte per byte)

  - Contoh: keyboard, mouse, terminal

- **Block Devices**

  - Ditandai dengan huruf `b` ketika dicek dengan `ls -l`  

  - Transfer data dalam bentuk blok  

  - Contoh: hard drive, SSD  

- **Pseudo Devices**  

  - Device virtual, tidak merepresentasikan hardware sungguhan  

  - Contoh: `/dev/null`, `/dev/zero`, `/dev/random`  

## Praktik

- Masuk ke direktori device:

    ```bash
    cd /dev
    ```

- Contoh device untuk hard drive:

    sda - hard drive utama  
    sda1 - partisi pertama  
 
- Membaca langsung dari partisi (hati-hati, bisa menghasilkan karakter biner acak):

    ```bash
    cat /dev/sda1
    ```

- Mengecek jenis device:

    ```bash
    ls -l
    ```

## Pseudo Devices

Pseudo Devices adalah **perangkat virtual** yang disediakan oleh kernel untuk **meniru perilaku perangkat fisik**.  
Digunakan untuk operasi input/output (I/O) tanpa melibatkan hardware secara langsung.

### /dev/null  
Membuang semua data yang dikirim ke sana (seperti “tempat sampah” untuk output).

echo 'Hello World!' > /dev/null

### /dev/random  
Menghasilkan **data acak** berdasarkan entropi sistem.

cat /dev/random > random  
head -c 10 /dev/random

### /dev/urandom  
Mirip dengan `/dev/random`, tetapi **tidak menunggu entropi tinggi** — lebih cepat namun sedikit kurang aman untuk kriptografi.

head -c 10 /dev/urandom

### /dev/stdin  
Mewakili **input standar** (biasanya dari keyboard atau hasil pipe).

### /dev/stdout  
Mewakili **output standar** (biasanya ke layar terminal).

### /dev/stderr  
Mewakili **output error standar** (biasanya juga ke layar terminal).