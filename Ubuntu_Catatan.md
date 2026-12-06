# CATATAN UBUNTU

## Repository ubuntu 24.04
Repository langsung ke ubuntu
```
sudo mv /etc/apt/sources.list.d/ubuntu.sources /etc/apt/sources.list.d/ubuntu.sources.bak
```
Lanjut perintah ini :
```
sudo nano /etc/apt/sources.list.d/ubuntu.sources
```
Masukan kode ini 24.04 (noble):
```
Types: deb
URIs: http://archive.ubuntu.com/ubuntu
Suites: noble noble-updates noble-backports
Components: main restricted universe multiverse
Signed-By: /usr/share/keyrings/ubuntu-archive-keyring.gpg

Types: deb
URIs: http://security.ubuntu.com/ubuntu
Suites: noble-security
Components: main restricted universe multiverse
Signed-By: /usr/share/keyrings/ubuntu-archive-keyring.gpg
```
Simpan kode, Lanjut
```
sudo apt update && sudo apt upgrade -y
```
Tunggu sampai selesai..

## Restart Server
Lanjutkan perintah server
```
shutdown -r now
```

### Pudin Saepudin
