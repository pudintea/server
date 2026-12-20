# INSTALL RUSTFS DI UBUNTU 26.04 MENGGUNAKAN DOCKER
Baik. Berarti kita akan menempatkan seluruh data RustFS di partisi /home, karena partisi tersebut memiliki kapasitas paling besar.

Saya menyarankan struktur instalasi seperti ini:
```
/home/
└── rustfs/
    ├── docker-compose.yml
    ├── .env
    ├── data/
    │   ├── bucket-data/
    │   └── object-data/
    ├── logs/
    └── backup/
```
Namun ada satu hal penting: bucket-data dan object-data di atas hanya gambaran direktori. RustFS tetap mengatur struktur internal penyimpanannya sendiri. Jangan membuat atau mengubah struktur internal bucket secara manual.

## 1. Konfigurasi lokasi penyimpanan

Kita akan menggunakan:
| Komponen | Lokasi|
|------|------|
|Instalasi Docker Compose | /home/rustfs|
|Data RustFS | /home/rustfs/data|
|Log RustFS | /home/rustfs/logs|
|Backup | /home/rustfs/backup|
Keuntungannya:

- Data tidak bercampur dengan sistem operasi.
- Data tetap ada meskipun container dihapus.
- Mudah dipindahkan ke disk lain.
- Lebih mudah melakukan backup.

## 2. Buat direktori RustFS

Jalankan di Ubuntu 26.04:
```
sudo mkdir -p /home/rustfs/data
sudo mkdir -p /home/rustfs/logs
sudo mkdir -p /home/rustfs/backup

sudo chown -R 10001:10001 /home/rustfs/data
sudo chown -R 10001:10001 /home/rustfs/logs
```
Untuk direktori backup, kita tidak perlu memberikan kepemilikan kepada user RustFS karena nantinya backup bisa dikelola secara terpisah.

## 3. Pastikan partisi /home benar-benar memiliki kapasitas besar

Sebelum melanjutkan, jalankan:
```
df -h /home
```
Untuk mengetahui perangkat hard disk yang digunakan:
```
lsblk -f
````
Dan:
```
findmnt /home
```
Contoh hasil yang kita harapkan:
```
Filesystem      Size  Used Avail Use%
/dev/sdb1       1.8T  100G  1.7T   6%
```
Jika hasilnya seperti ini, berarti /home menggunakan partisi terpisah dengan kapasitas besar.

Catatan penting: Menempatkan data RustFS di /home tidak otomatis memindahkan image dan container Docker ke sana.
Secara default Docker menyimpan datanya di /var/lib/docker. Untuk saat ini saya sarankan kita memindahkan hanya data RustFS dahulu.
Ini lebih sederhana dan mengurangi risiko mengganggu Docker.

## 4. Instal Docker pada Ubuntu 26.04

Ubuntu 26.04 LTS sudah tercantum sebagai sistem operasi yang didukung dalam dokumentasi Docker.

Docker Docs

Gunakan repository resmi:
```
sudo apt update
sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL \
https://download.docker.com/linux/ubuntu/gpg \
-o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
```
Tambahkan repository:
```
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF
```
Instal Docker:
```
sudo apt update

sudo apt install -y \
docker-ce \
docker-ce-cli \
containerd.io \
docker-buildx-plugin \
docker-compose-plugin
```
Aktifkan:
```
sudo systemctl enable --now docker
```
Tes:
```
docker compose version
```
Dokumentasi: Docker Engine Ubuntu Installation (https://docs.docker.com/engine/install/ubuntu/?utm_source=chatgpt.com).

## 5. Buat Docker Compose khusus /home/rustfs

Buat file:
```
mkdir -p /home/rustfs
cd /home/rustfs
sudo nano docker-compose.yml
```
Gunakan konfigurasi berikut. Saya pisahkan proses pengaturan permission agar hanya direktori data dan log yang diubah kepemilikannya.
```
services:
  rustfs-init:
    image: alpine:latest
    container_name: rustfs-init
    user: "0:0"
    volumes:
      - /home/rustfs/data:/fix_data
      - /home/rustfs/logs:/fix_logs
    command:
      - sh
      - -c
      - chown -R 10001:10001 /fix_data /fix_logs
    restart: "no"

  rustfs:
    image: rustfs/rustfs:latest
    container_name: rustfs
    restart: unless-stopped

    depends_on:
      rustfs-init:
        condition: service_completed_successfully

    ports:
      - "9000:9000"
      - "9001:9001"

    environment:
      RUSTFS_ACCESS_KEY: ${RUSTFS_ACCESS_KEY}
      RUSTFS_SECRET_KEY: ${RUSTFS_SECRET_KEY}

      RUSTFS_ADDRESS: "0.0.0.0:9000"
      RUSTFS_CONSOLE_ADDRESS: "0.0.0.0:9001"
      RUSTFS_CONSOLE_ENABLE: "true"

      RUSTFS_OBS_LOGGER_LEVEL: "info"
      RUSTFS_OBS_LOG_DIRECTORY: "/var/log/rustfs/"

    volumes:
      - /home/rustfs/data:/data
      - /home/rustfs/logs:/var/log/rustfs/

    command: /data
```

Konfigurasi menggunakan pola permission initialization yang didokumentasikan RustFS.

## 6. Buat file .env
```
sudo nano /home/rustfs/.env
```
Isi:
```
RUSTFS_ACCESS_KEY=RustFSAdmin2026
RUSTFS_SECRET_KEY=GANTI_DENGAN_SECRET_ACAK
```
Buat secret acak:
```
openssl rand -hex 32
```
Amankan:
```
sudo chmod 600 /home/rustfs/.env
```
33 7. Jalankan RustFS
```
cd /home/rustfs
sudo docker compose pull
sudo docker compose up -d
```
Periksa:
```
sudo docker compose ps
```
Periksa log:
```
sudo docker compose logs -f rustfs
```
Tes API:
```
curl http://localhost:9000/health
```
Akses dashboard:
```
http://IP-SERVER:9001
```
S3 API:
```
http://IP-SERVER:9000
```
## 8. Bagaimana penyimpanan bucket nantinya?

Misalnya Anda membuat tiga bucket:

/home/rustfs/data

Bucket: dokumen

PDF, Word, Excel, arsip dokumen

Bucket: gambar

JPG, PNG, foto, hasil scan

Bucket: backup

Backup database dan aplikasi

Semua bucket disimpan oleh RustFS pada lokasi data yang sama, yaitu /home/rustfs/data.

Anda tidak perlu membuat direktori fisik untuk setiap bucket. Pengelolaan bucket dilakukan melalui Console atau S3 API.

