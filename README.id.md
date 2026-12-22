<div align="right">

[English](README.md) · **Bahasa Indonesia**

</div>

# Fruit Market: toko buah dengan aplikasi pelanggan

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)
[![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)](#tech-stack)
[![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)](#tech-stack)

Fruit Market menjual buah secara online. Pelanggan menjelajah katalog, menyimpan favorit, memesan, dan melacak pengiriman; admin mengelola kategori, item, harga, dan pesanan; kurir menangani tugas antarannya. API Node.js dan MySQL dengan Socket.IO mengirim pembaruan pesanan secara langsung.

**Bentuk produk:** proyek full-stack, aplikasi Flutter (`fruit_market_flutter`) dengan tiga peran dan API Express (`fruit_market_node`) di atas MySQL. Berjalan lokal; belum ada versi yang di-hosting.

## Daftar isi

- [Latar belakang](#latar-belakang)
- [Fitur](#fitur)
- [Arsitektur](#arsitektur)
- [Tech stack](#tech-stack)
- [Pengujian](#pengujian)
- [Status](#status)
- [Memulai](#memulai)
- [Penulis](#penulis)

## Latar belakang

Banyak penjual buah lokal belum punya saluran online, dan pelanggan tidak bisa melihat stok atau status pengiriman. Proyek ini membangun tiga sisi toko antar kecil, yaitu pelanggan, admin, dan kurir, di atas satu API.

## Fitur

**Pelanggan**
- Daftar dengan kode negara dan OTP, masuk, dan profil.
- Katalog buah, favorit, dan keranjang.
- Pesanan dengan riwayat dan pelacakan status.
- Alamat dan kartu pembayaran.

**Admin dan kurir**
- Dasbor admin untuk mengelola kategori, item, harga, pengguna, dan pesanan.
- Layar kurir untuk antaran yang ditugaskan.

**Server**
- REST API Express di atas MySQL, dengan skema di `fruit_market_app.sql`.
- Socket.IO untuk status pesanan secara langsung.

## Arsitektur

```mermaid
flowchart LR
    C["Aplikasi pelanggan"] --> API["API Express<br/>Node.js"]
    A["Layar admin"] --> API
    K["Layar kurir"] --> API
    API --> DB[("MySQL")]
    API -- "Socket.IO" --> C
```

## Tech stack

| Lapisan | Teknologi |
| --- | --- |
| Bahasa dan framework | Flutter, Dart (SDK `^3.6.0`) |
| Jaringan | http, Socket.IO client |
| Penyimpanan di perangkat | shared_preferences |
| Antarmuka | intl, cached_network_image, fl_chart |
| Fitur perangkat | image_picker, geolocator |
| Back end | Node.js, Express, Socket.IO |
| Database | MySQL |

## Pengujian

Belum ada tes proyek. Satu-satunya tes adalah tes counter bawaan `flutter create`, dan tidak sesuai dengan aplikasi ini.

## Status

Proyek belajar yang berjalan lokal. Metode pembayaran ditampilkan tetapi tidak diproses, dan API belum punya pengaturan deployment.

## Memulai

### Prasyarat

- Flutter 3.27 atau rilis 3.x yang lebih baru (Dart SDK `^3.6.0`)
- Node.js LTS dan server MySQL untuk API.

### Menjalankan

```bash
git clone https://github.com/Rizky28eka/fruit-market.git
cd fruit-market/fruit_market_flutter
flutter pub get
flutter run
```

Jalankan API dulu: di `fruit_market_node`, jalankan `npm install`, impor `fruit_market_app.sql` ke database MySQL, atur koneksi di `config/default.json`, lalu `npm start`. Aplikasi memanggil `http://localhost:3003` (`lib/common/globs.dart`); pakai IP komputer bila dijalankan di ponsel.

## Penulis

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
