# Backup Database
## 1. Mengenal jenis backup PostgreSQL
Ada tiga metode yang perlu kamu ketahui:
```
pg_dump
```
Backup satu database
```
pg_dumpall
```
Backup seluruh database dalam satu server PostgreSQL
```
pg_basebackup
```
Backup fisik seluruh cluster PostgreSQL

- Untuk pemula, saya sarankan mulai dari pg_dump.

## 2. Backup database menggunakan pg_dump
Misalnya kamu memiliki database:
```
Nama database: db_toko
Username: postgres
Host: localhost
Port: 5432
```
Jalankan perintah berikut di Terminal atau CMD:
```
pg_dump -U postgres -h localhost -p 5432 -d db_toko -F c -f backup_db_toko.dump
```
Penjelasan perintah:
```
Parameter
Fungsi
-U postgres, Username database
-h localhost, Alamat server
-p 5432, Port PostgreSQL
-d db_toko, Database yang dibackup
-F c, Format custom
-f, Nama file hasil backup
```
Jika berhasil, kamu akan mendapatkan file:
```
backup_db_toko.dump
```
Rekomendasi
-Gunakan format -F c karena fleksibel dan bisa direstore menggunakan pg_restore.

## 3. Cara restore database
Misalnya kamu ingin mengembalikan backup tadi.
Pertama, buat database kosong:
```
createdb -U postgres db_toko_baru
```
Kemudian restore:
```
pg_restore -U postgres -h localhost -p 5432 -d db_toko_baru backup_db_toko.dump
```
Sekarang database db_toko_baru sudah berisi data dari hasil backup.

### Pudin Saepudin
