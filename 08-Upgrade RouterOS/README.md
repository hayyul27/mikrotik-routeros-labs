# Lab 08 - Upgrade RouterOS

## Tujuan

Memperbarui versi RouterOS dengan urutan yang aman: membuat titik pemulihan, mengecek ruang disk, memilih channel, mengunduh paket, restart, lalu memverifikasi versi dan konfigurasi.

## Topologi

Topologi sama dengan Lab 04 sampai Lab 07. Upgrade membutuhkan router terhubung ke internet untuk mengunduh paket, dan jalurnya sudah dibangun di Lab 04.

![](images/topologi.png)

| Perangkat | Interface | IP Address |
|---|---|---|
| R1 | ether1 (WAN) | Dinamis dari node NAT (DHCP) |
| R1 | ether2 (LAN) | 192.168.10.1/24 |
| PC1 | eth0 | 192.168.10.2/24 |
```

## Langkah

### 1. Membuat titik pemulihan

Login ke router, lalu buat  file backup dan export:

```
/system backup save name=sebelum-upgrade
/export file=sebelum-upgrade
```

File `.backup` menyimpan konfigurasi lengkap untuk dipulihkan, sedangkan `.rsc` adalah catatan berbentuk teks yang bisa dibaca.

### 2. Memeriksa ruang disk

```
/system resource print
/file print
```

![](images/disk-old.png)

Ruang kosong yang tercatat sebelum upgrade: (69.6 Mib).

### 3. Mengecek versi

```
/system package update check-for-updates
```

Perbandingan dua channel dari Lab 06:

| Channel | Versi terpasang | Versi yang ditawarkan |
|---|---|---|
| stable | 7.21.5 | 7.25.2 |
| long-term | 7.21.5 | 7.24.7 |

Channel yang dipilih pada lab ini adalah **stable**, dengan versi tujuan 7.25.2. Alasan memilih stable: Untuk mencoba versi yang paling baru.

### 4. Mengunduh paket

```
/system package update download
/file print
```

![](images/download.png)

Perintah pertama mengunduh paket dari server MikroTik, dan `/file print` memperlihatkan file paket berekstensi `.npk` beserta ukurannya. Unduhan ditunggu sampai selesai sebelum lanjut.

### 5. Restart untuk menerapkan upgrade

```
/system reboot
```

RouterOS memasang paket baru saat booting. Pada emulasi QEMU yang lambat, proses ini membutuhkan waktu beberapa menit, jadi node tidak disentuh selama menunggu. Router sempat tidak merespons selama: (isi perkiraan waktunya).

### 6. Verifikasi

```
/system resource print
/system package update check-for-updates
```

![](images/new-version.png)

| | Sebelum | Sesudah |
|---|---|---|
| Versi RouterOS | 7.21.5 | 7.25.2 |

Status pada `check-for-updates` setelah upgrade: `finding out latest version..`.

Konfigurasi dicek ulang untuk memastikan upgrade tidak mengubah apa pun:

```
/ip address print
/ip dhcp-client print
/ip firewall nat print
/user print
/ping 8.8.8.8 count=2
```

Pastikan konfigurasi yang sudah ada sebelumnya tidak berubah ataupun terhapus.
