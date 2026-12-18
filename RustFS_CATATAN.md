Bisa. Bahkan, kita bisa menggunakan partisi /home sebagai tempat penyimpanan utama RustFS tanpa perlu menambah atau memindahkan partisi.

Untuk kondisi server Anda, saya menyarankan Native Installation (tanpa Docker) agar RustFS berjalan langsung sebagai service di Ubuntu 26.04.

Kita akan membuat konfigurasi yang siap digunakan sebagai Object Storage Server untuk aplikasi, website, backup, maupun penyimpanan file melalui S3 API.

1. Rancangan instalasi RustFS

Kita gunakan pembagian storage seperti ini:

Layout disk Ubuntu

Partisi root /

100 GB

Ubuntu, aplikasi, konfigurasi, log, dan system files.

Partisi home /home

120 GB

Data Object Storage RustFS.

Direktori penyimpanan RustFS

/home/rustfs-data

Seluruh objek yang di-upload akan disimpan di sini.

Struktur direktori yang akan kita buat:

text

/
├── opt/
│   └── rustfs/
│       └── rustfs             # Binary RustFS
│
├── etc/
│   └── rustfs/
│       └── rustfs.env         # Konfigurasi rahasia
│
├── home/
│   └── rustfs-data/           # DATA OBJECT STORAGE
│       ├── bucket-1/
│       ├── bucket-2/
│       └── ...
│
└── var/
    └── log/

Catatan: nama bucket dan objek dikelola oleh RustFS, bukan berarti setiap bucket harus dibuat sebagai direktori secara manual.

Penting: Partisi /home harus ter-mount sebelum RustFS berjalan. Kita akan mengatur dependensi systemd supaya RustFS tidak berjalan ketika partisi storage belum tersedia.

2. Pastikan partisi /home sudah benar

Jalankan:

bash

lsblk -f

Kemudian:

bash

df -hT

Contoh hasil yang diharapkan:

text

Filesystem     Type  Size  Used Avail Mounted on
/dev/sda2      ext4  100G   10G   90G /
/dev/sda3      ext4  120G    2G  118G /home

Nama device Anda bisa berbeda, misalnya /dev/nvme0n1p2.

Pastikan /home memang merupakan partisi terpisah.

Periksa konfigurasi mount:

bash

cat /etc/fstab

Jangan mengubah partisi atau melakukan format ulang. Kita hanya akan membuat direktori di dalam /home yang sudah ada.

3. Instalasi RustFS Native di Ubuntu 26.04

Dokumentasi resmi RustFS menyediakan installer Linux yang otomatis memasang binary dan membuat service systemd. Kita akan menggunakan pendekatan tersebut, lalu mengarahkan storage ke /home/rustfs-data.

RustFS Documentation

+1

Langkah 1 — Install kebutuhan sistem

bash

sudo apt update
sudo apt install -y curl wget unzip openssl ca-certificates

Periksa arsitektur CPU:

bash

uname -m

Hasil umumnya:

- x86_64: server Intel/AMD 64-bit.
- aarch64: server ARM 64-bit.

Langkah 2 — Persiapkan direktori storage

Buat user khusus RustFS:

bash

sudo useradd \
  --system \
  --home-dir /nonexistent \
  --shell /usr/sbin/nologin \
  rustfs

Jika user sudah ada, perintah tersebut akan memberikan informasi bahwa user sudah tersedia.

Buat direktori:

bash

sudo mkdir -p /home/rustfs-data
sudo mkdir -p /var/log/rustfs
sudo mkdir -p /etc/rustfs

Atur kepemilikan:

bash

sudo chown -R rustfs:rustfs /home/rustfs-data
sudo chown -R rustfs:rustfs /var/log/rustfs
sudo chmod 750 /home/rustfs-data
sudo chmod 750 /var/log/rustfs

Catatan: Kita sengaja tidak menggunakan chmod 777. Data storage harus hanya bisa diakses oleh user yang berwenang.

Langkah 3 — Install RustFS

Unduh installer resmi:

bash

curl -O https://rustfs.com/install_rustfs.sh

Periksa isi script sebelum menjalankannya:

bash

less install_rustfs.sh

Setelah memastikan sumbernya benar, jalankan:

bash

sudo bash install_rustfs.sh

Installer resmi akan memasang binary ke /usr/local/bin/rustfs dan mendaftarkan service rustfs.

Perhatian: Installer bawaan menggunakan lokasi data default /data/rustfs0. Jangan langsung menjalankan service dengan konfigurasi default karena kita ingin menggunakan /home/rustfs-data.

Periksa hasil instalasi:

bash

rustfs --version

dan:

bash

sudo systemctl status rustfs

Langkah 4 — Konfigurasi storage di /home

Buat konfigurasi:

bash

sudo nano /etc/default/rustfs

Isi:

ini

RUSTFS_ACCESS_KEY=RUSTFSADMIN2026
RUSTFS_SECRET_KEY=GANTI_DENGAN_SECRET_YANG_KUAT

RUSTFS_VOLUMES="/home/rustfs-data"

RUSTFS_ADDRESS=":9000"
RUSTFS_CONSOLE_ADDRESS=":9001"
RUSTFS_CONSOLE_ENABLE=true

RUSTFS_OBS_LOGGER_LEVEL=warn
RUSTFS_OBS_LOG_DIRECTORY="/var/log/rustfs/"

Ganti credential dengan nilai acak milik Anda. Access key sebaiknya hanya menggunakan huruf kapital dan angka. Secret key harus kuat dan tidak boleh dibagikan.

Buat secret key acak dengan:

bash

openssl rand -hex 32

Amankan konfigurasi:

bash

sudo chown root:root /etc/default/rustfs
sudo chmod 600 /etc/default/rustfs

RUSTFS_VOLUMES adalah variabel penting yang menentukan lokasi penyimpanan objek RustFS.

GitHub

+1

Langkah 5 — Membuat systemd service

RustFS harus berjalan otomatis setelah Ubuntu restart.

Kita juga akan memastikan systemd menunggu /home tersedia sebelum menjalankan RustFS.

Buat user khusus jika belum ada:

bash

getent group rustfs >/dev/null || sudo groupadd --system rustfs

id rustfs >/dev/null 2>&1 || \
sudo useradd --system -g rustfs \
  --home-dir /nonexistent \
  --shell /usr/sbin/nologin rustfs

Atur permission:

bash

sudo chown -R rustfs:rustfs /home/rustfs-data
sudo chown -R rustfs:rustfs /var/log/rustfs

Buat service:

bash

sudo nano /etc/systemd/system/rustfs.service

Isi:

ini


[Unit]
Description=RustFS Object Storage Server
Documentation=https://docs.rustfs.com/
Wants=network-online.target
After=network-online.target
RequiresMountsFor=/home/rustfs-data

[Service]
Type=notify
NotifyAccess=main

User=rustfs
Group=rustfs

WorkingDirectory=/usr/local
EnvironmentFile=/etc/default/rustfs

ExecStart=/usr/local/bin/rustfs /home/rustfs-data

Restart=always
RestartSec=10

LimitNOFILE=1048576
LimitNPROC=32768
TasksMax=infinity

NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=full
ProtectHome=false

ReadWritePaths=/home/rustfs-data
ReadWritePaths=/var/log/rustfs

StandardOutput=journal
StandardError=journal

TimeoutStartSec=120
TimeoutStopSec=30

[Install]
WantedBy=multi-user.target


Ada dua konfigurasi yang sangat penting:

- RequiresMountsFor=/home/rustfs-data: memastikan filesystem yang menampung direktori storage sudah ter-mount.
- ProtectHome=false: diperlukan karena RustFS harus bisa mengakses /home/rustfs-data.

Konfigurasi tersebut juga menggunakan user khusus, bukan root.

Langkah 6 — Aktifkan RustFS

Reload systemd:

bash

sudo systemctl daemon-reload

Aktifkan service:

bash

sudo systemctl enable --now rustfs

Periksa status:

bash

sudo systemctl status rustfs

Hasil yang diharapkan:

text

Active: active (running)

Periksa log:

bash

sudo journalctl -u rustfs -f

Jika terjadi error permission:

bash

sudo chown -R rustfs:rustfs /home/rustfs-data
sudo systemctl restart rustfs

RustFS Documentation

+1

Langkah 7 — Verifikasi storage benar-benar menggunakan /home

Jalankan:

bash

findmnt /home

Lalu:

bash

df -h /home

Pastikan RustFS menggunakan direktori yang benar:

bash

sudo systemctl show rustfs -p ExecStart

Cek kesehatan API:

bash

curl -i http://127.0.0.1:9000/health

Bila sukses, lanjutkan pengujian upload file pada bagian berikutnya.

4. Jika binary belum terpasang

Karena kita menggunakan Native Installation, pastikan binary RustFS sudah tersedia.

Untuk server AMD64:

bash

cd /tmp

wget https://dl.rustfs.com/artifacts/rustfs/release/rustfs-linux-x86_64-musl-latest.zip

unzip rustfs-linux-x86_64-musl-latest.zip

sudo install -m 755 rustfs /usr/local/bin/rustfs

Untuk server ARM64, gunakan paket rustfs-linux-aarch64-musl-latest.zip.

Cek:

bash

/usr/local/bin/rustfs --version

Saya menyarankan metode binary manual ini jika Anda ingin mengontrol service sendiri. Jadi, tidak perlu menjalankan installer otomatis sekaligus membuat service manual di atas. Pilih satu metode saja agar tidak terjadi konflik konfigurasi.

Dokumentasi: RustFS Linux Prerequisites and Service Setup (https://docs.rustfs.com/en/installation/linux/prerequisites-and-service?utm_source=chatgpt.com).

5. Pengamanan jaringan

Install dan aktifkan UFW jika belum tersedia:

bash

sudo apt install ufw -y

Misalnya IP komputer administrator adalah 192.168.1.10:

bash

sudo ufw allow OpenSSH
sudo ufw allow from 192.168.1.10 to any port 9001 proto tcp
sudo ufw allow from 192.168.1.0/24 to any port 9000 proto tcp
sudo ufw enable

Sesuaikan subnet dengan jaringan Anda.

Jangan membuka port 9000 dan 9001 ke seluruh internet tanpa pengamanan.

Untuk akses production melalui domain, nantinya kita bisa menggunakan reverse proxy HTTPS dengan Caddy atau Nginx.

Contoh rancangan:

Komponen | Alamat
S3 API | https://s3.domainanda.com
Web Console | https://storage.domainanda.com
Backend | 127.0.0.1:9000 dan 127.0.0.1:9001

Jangan mengaktifkan konfigurasi domain tersebut sebelum DNS, TLS, dan aturan firewall disiapkan.

6. Pengujian upload dan download

Install AWS CLI:

bash

sudo apt install awscli -y

Set credential:

bash

export AWS_ACCESS_KEY_ID="ACCESS_KEY_ANDA"
export AWS_SECRET_ACCESS_KEY="SECRET_KEY_ANDA"
export AWS_DEFAULT_REGION="us-east-1"

Buat bucket:

bash

aws --endpoint-url http://127.0.0.1:9000 \
s3 mb s3://backup-server

Buat file percobaan:

bash

echo "Testing RustFS Ubuntu 26.04" > test.txt

Upload:

bash

aws --endpoint-url http://127.0.0.1:9000 \
s3 cp test.txt s3://backup-server/

Lihat file:

bash

aws --endpoint-url http://127.0.0.1:9000 \
s3 ls s3://backup-server/

Download:

bash

aws --endpoint-url http://127.0.0.1:9000 \
s3 cp s3://backup-server/test.txt hasil.txt

Jika berhasil, berarti fungsi dasar S3 API sudah berjalan.

7. Hal penting sebelum disebut production-ready

Ada tiga hal yang perlu diperhatikan dalam konfigurasi storage Anda.

A. Filesystem /home

RustFS merekomendasikan XFS untuk disk data dan memperingatkan bahwa ext4, Btrfs, serta ZFS dapat menyebabkan penurunan performa atau perilaku yang tidak diharapkan.

RustFS Documentation

Namun, karena /home Anda sudah terpasang, jangan format ulang sekarang.

Periksa dahulu:

bash

findmnt -no SOURCE,FSTYPE,TARGET /home

Jika hasilnya ext4, kita perlu mempertimbangkan migrasi storage ke XFS untuk deployment yang benar-benar mengikuti rekomendasi resmi RustFS.

B. Tidak ada redundansi

Dengan satu server dan satu partisi storage, konfigurasi ini termasuk Single Node Single Disk.

Artinya, jika disk rusak, data bisa hilang. Backup harus disimpan pada perangkat atau server lain.

RustFS Documentation

C. Backup otomatis

Untuk production, siapkan:

- Backup data ke server lain.
- Backup konfigurasi /etc/default/rustfs.
- Monitoring kapasitas disk.
- Monitoring service dan log.
- Pengujian restore secara berkala.

Jangan menganggap RAID atau snapshot pada disk yang sama sebagai pengganti backup eksternal.

8. Saya ingin memastikan konfigurasi disk Anda sebelum melanjutkan

Ada satu hal yang perlu kita pastikan: dokumentasi RustFS saat ini menyebut Ubuntu 22.04 sebagai OS yang sesuai pada panduan Linux, tetapi belum secara eksplisit mencantumkan Ubuntu 26.04 sebagai versi yang tervalidasi. Jadi, instalasi di 26.04 perlu diuji terlebih dahulu sebelum menerima data production.

RustFS Documentation

+1

Sebelum menjalankan instalasi final, silakan jalankan tiga perintah berikut dan kirim hasilnya kepada saya:

bash

lsblk -f

bash

df -hT

bash

findmnt /home

Saya akan bantu memastikan:

1. Partisi /home benar-benar terpisah dari /.
2. Filesystem yang digunakan ext4 atau XFS.
3. Direktori RustFS tidak mengganggu file home yang sudah ada.
4. Konfigurasi systemd benar-benar menunggu partisi /home.
5. Storage RustFS menggunakan kapasitas partisi /home, bukan partisi root 100 GB.

Target akhir kita: RustFS Native berjalan otomatis saat Ubuntu booting, Web Console dapat diakses secara aman, S3 API berfungsi, dan seluruh data tersimpan di partisi /home tanpa memenuhi partisi root /.

Saya sarankan kita pastikan kondisi disk dahulu supaya tidak ada risiko kehilangan data saat instalasi.
