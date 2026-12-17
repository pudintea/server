# Cara Install Mikrotik CHR di VPS KVM Ubuntu

## Persiapan Install Mikrotik CHR
--VPS KVM Linux sistem operasi Ubuntu 20.04 – 24.04.
- 1 Core (minimum)
- RAM 256 MB (minimum)
- Disk space 5GB (disesuaikan dengan kebutuhan)
- IP Public
- Akses root sistem operasi
- PuTTY, untuk keperluan SSH/Terminal
- Koneksi Internet
- Aplikasi Winbox

## Tahap Instalasi
Masuk winbox dan masukan perintah ini
```
sudo apt-get update && sudo apt-get upgrade -y
```
Langkah selanjutnya yaitu melakukan instalasi Mikrotik CHR di VPS Anda. Silahkan copy paste perintah berikut di terminal/putty.
```
wget https://download.mikrotik.com/routeros/7.23.7/chr-7.23.7.img.zip -O chr.img.zip && \
gunzip -c chr.img.zip > chr.img && \
mount -o loop,offset=$((512*65570)) chr.img /mnt && \
ADDRESS=ip addr show eth0 | grep global | cut -d' ' -f 6 | head -n 1 && \
GATEWAY=ip route list | grep default | cut -d' ' -f 3 && \
echo "/ip address add address=$ADDRESS interface=[/interface ethernet find where name=ether1]
/ip route add gateway=$GATEWAY
" > /mnt/rw/autorun.scr && \
umount /mnt && \
echo u > /proc/sysrq-trigger && \
dd if=chr.img bs=1024 of=/dev/vda
```
Versi terbaru di 7.24.8 long-term
```
wget https://download.mikrotik.com/routeros/7.24.8/chr-7.23.7.img.zip -O chr.img.zip && \
gunzip -c chr.img.zip > chr.img && \
mount -o loop,offset=$((512*65570)) chr.img /mnt && \
ADDRESS=ip addr show eth0 | grep global | cut -d' ' -f 6 | head -n 1 && \
GATEWAY=ip route list | grep default | cut -d' ' -f 3 && \
echo "/ip address add address=$ADDRESS interface=[/interface ethernet find where name=ether1]
/ip route add gateway=$GATEWAY
" > /mnt/rw/autorun.scr && \
umount /mnt && \
echo u > /proc/sysrq-trigger && \
dd if=chr.img bs=1024 of=/dev/vda
```
Silahkan tunggu sampai proses installasi selesai.

## Restart / Reboot VPS
Karena sistem file Ubuntu sudah tertimpa oleh RouterOS, perintah reboot biasa tidak akan berfungsi. Gunakan perintah hard reboot melalui sysrq:
```
/proc/sysrq-trigger
```
Karena saya menggunakan VPS Tencent, saya klik Restart saja di Dashboard login akun tencent saya.
Tunggu beberapa saat karena prosess booting bisa sampai 10 - 15 menit.

## Pudin Saepudin
