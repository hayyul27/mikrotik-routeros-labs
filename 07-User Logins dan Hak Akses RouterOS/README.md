# LAB 07-User Logins dan Hak Akses RouterOS

## Tujuan 

Mengenali cara RouterOS mengelola user dan grup, membuat user dan hak akses berbeda, membuktikan hak akses itu bekerja.

## Topologi

Disini kita pake topologi yang sama dengan LAB 04 dan 06.

![](images/topologi.png)

| Perangkat | Interface | IP Address |
|---|---|---|
| R1 | ether1 (WAN) | Dinamis dari node NAT (DHCP) |
| R1 | ether2 (LAN) | 192.168.10.1/24 |
| PC1 | eth0 | 192.168.10.2/24 |

## Langkah

### Melihat kondisi awal

```routeros
/user print
/user group print
user active print
```

![](images/user-awal.png)

Penjelasan hasilnya:

- `/user print` menampilkan daftar user. Pada kondisi awal hanya ada `admin`.
- `/user group print` menampilkan grup bawaan beserta izin (policy) di dalamnya. Grup menentukan apa yang boleh dilakukan user.
- `/user active print` menampilkan siapa yang sedang login dan darimana.

catatan: `admin` adalah user yang kita gunakan saat ini.

### Membuat grup dengan hak akses terbatas

```routeros
/user group add name=viewer policy=local,read,test
/user group print
```
![](images/grup-viewer.png)

Penjelasan:

Grup `viewer` hanya mendapat tiga izin: login lewat console lokal (`local`), membaca konfigurasi (`read`), dan memakai alat tes seperti ping (`test`). Tidak ada izin `write`, jadi user di grup ini tidak bisa mengubah konfigurasi. Ini adalah penerapan prinsip hak akses minimum: berikan hanya yang dibutuhkan.

### Membuat dua user baru

```routeros
/user add name=kars group=full password=atur-sendiri
/user add name=guest group=viewer password=atur-sendiri
/user print
```
![](images/user-baru.png)

Penjelasan:

Nilai `password` pada perintah di atas hanya contoh penulisan, bukan password yang dipakai di lab. User `kars` berada di `full` sebagai pengganti admin, dan user `guest` berada di grup `viewer` untuk akses terbatas.

### Menguji user dengan hak terbatas

![](images/login-guest.png)

Sesi console ditutup dengan `/quit`, lalu login memakai user `guest`. Dan jalankan perintah berikut:

```routeros
/ip address print
/system identity set name=test
```
![](images/guest-test.png)

Penjelasan:

- perintah pertama membaca berhasil
- perintah kedua mengubah konfigurasi ditolak. Pesan penolakan di lab ini: (not enough permissions (9)).

Hasil tersebut membuktikan grup `viewer` bekerja sesuai izin yang diberikan.

### Menguji user dengan hak penuh

![](images/login-kars.png)

Login memakai user `kars`, lalu:

```routeros
/system identity print
/user print
```

![](images/test-kars.png)

Daftar user bisa dilihat dan konfigurasi bisa diubah, jadi user `kars` berfungsi sebagai pengganti `admin`. Langkah berikutnya baru dikerjakan setelah login `kars` terbukti berhasil, supaya tidak terkunci dari router.

### Mengamankan akun admin bawaan

Nonaktifkan admin jika ingin menggunakan user `kars` sebagai user utama. jalankan perintah berikut:

```routeros
/user disable admin
/user print
```

![](images/admin-disable.png)

Pastikan user admin bertanda `x` disampingnya.

