<div align="center">

# ShopEase – Online Store

**Aplikasi E-Commerce berbasis Web dengan CodeIgniter 4, MySQL, dan Bootstrap 5**

![PHP](https://img.shields.io/badge/PHP-8%2B-777BB4?logo=php&logoColor=white)
![CodeIgniter](https://img.shields.io/badge/CodeIgniter-4-EF4223?logo=codeigniter&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-MariaDB-4479A1?logo=mysql&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5-7952B3?logo=bootstrap&logoColor=white)
![Chart.js](https://img.shields.io/badge/Chart.js-4-FF6384?logo=chartdotjs&logoColor=white)

</div>

---

## Tentang Proyek

**ShopEase – Online Store** adalah aplikasi toko online (e-commerce) end-to-end yang dikembangkan sebagai proyek **Hands-On Lab (Praktikum 1–12)** mata kuliah **Web Framework**. Aplikasi menerapkan arsitektur **MVC** dengan **autentikasi multi-role** (Admin, Operator, Customer).

Alur bisnis yang dicakup:

```
Katalog → Keranjang → Checkout → Upload Bukti Bayar → Verifikasi Admin → Pengiriman → Tracking
```

---

## Teknologi yang Digunakan

| Komponen | Teknologi |
|---|---|
| Backend | PHP 8+ & CodeIgniter 4 (arsitektur MVC) |
| Database | MySQL / MariaDB (`db_shopease`) |
| Frontend | HTML5, CSS3, Bootstrap 5, Bootstrap Icons |
| Visualisasi Data | Chart.js (grafik penjualan di dashboard) |
| Web Server | Apache (XAMPP / Laragon) atau `php spark serve` |

---

## Fitur Utama

### Public / Pengunjung
- Halaman **Home**, **About**, dan **Contact**
- **Katalog produk** dengan pencarian kata kunci, filter kategori, pengurutan, dan pagination
- **Detail produk** beserta produk terkait

### Customer
- **Registrasi & Login**
- **Alamat pengiriman**: disimpan saat checkout dan dapat dipakai ulang di pesanan berikutnya
- **Shopping Cart berbasis database**: tambah item, ubah kuantitas, hapus item, subtotal & total otomatis
- **Checkout** dengan validasi stok dan **Database Transaction**
- **Upload bukti pembayaran** (dan unggah ulang jika ditolak)
- **Riwayat pesanan** dan detail pesanan
- **Pelacakan pengiriman** (linimasa status, kurir, dan nomor resi)

### Admin / Operator

| Fitur | Admin | Operator |
|---|:---:|:---:|
| Dashboard statistik & grafik penjualan harian (Chart.js) | ✅ | ✅ |
| CRUD Kategori (dengan pengecekan relasi produk) | ✅ | ✅ |
| CRUD Produk (termasuk upload & ganti gambar) | ✅ | ✅ |
| Manajemen Pesanan | ✅ | ❌ |
| Verifikasi Pembayaran (Approve / Reject) | ✅ | ❌ |
| Manajemen Pengiriman (kurir & nomor resi) | ✅ | ❌ |

> Data transaksi tidak pernah dihapus fisik; perubahan dilakukan melalui pembaruan status.

---

## Skema Database

Database: **`db_shopease`** (10 tabel relasional, InnoDB, `utf8mb4`).

| No | Tabel | Fungsi Utama |
|:--:|---|---|
| 1 | `users` | Akun pengguna dengan role `admin`, `operator`, `customer` |
| 2 | `categories` | Kategori produk (nama, slug, deskripsi) |
| 3 | `products` | Data produk: harga, stok, gambar, status `active`/`inactive` |
| 4 | `addresses` | Alamat pengiriman milik customer |
| 5 | `carts` | Keranjang belanja (satu keranjang per customer) |
| 6 | `cart_items` | Item di dalam keranjang beserta kuantitasnya |
| 7 | `orders` | Header pesanan: nomor pesanan, subtotal, total, status pesanan |
| 8 | `order_items` | Rincian item pesanan (snapshot nama & harga saat checkout) |
| 9 | `payments` | Pembayaran: bukti transfer, status `unpaid`/`submitted`/`verified`/`rejected`, verifikator |
| 10 | `shipments` | Pengiriman: kurir, nomor resi, status, waktu kirim & diterima |

---

## Fitur Keamanan

| Fitur | Implementasi |
|---|---|
| **Proteksi CSRF** | Filter `csrf` aktif global dan `<?= csrf_field() ?>` pada seluruh form POST (termasuk logout, hapus, dan aksi persetujuan) |
| **Pencegahan XSS** | Semua output view dibungkus `esc()` (konteks HTML maupun atribut) |
| **Hashing password** | `password_hash()` saat registrasi dan `password_verify()` saat login, dengan `password_needs_rehash()` |
| **RBAC** | `app/Filters/AuthFilter.php` membatasi akses per role (`auth:admin`, `auth:admin,operator`, `auth:customer`) pada route |
| **Keamanan upload file** | Validasi ukuran (maks. 2 MB), ekstensi (`jpg`, `jpeg`, `png`, `webp`), MIME type (`image/jpeg`, `image/png`, `image/webp`), `is_image`, dan nama file acak lewat `getRandomName()` |
| **Integritas checkout** | Seluruh proses dibungkus `transBegin()` / `transCommit()` / `transRollback()`, harga & total **dihitung ulang di server**, baris produk dikunci (`FOR UPDATE`) agar stok tidak minus |
| **Proteksi login** | Throttling 5 percobaan per menit per IP dan regenerasi session setelah login |
| **Kontrol kepemilikan data** | Customer hanya dapat mengakses pesanan, keranjang, dan alamat miliknya sendiri |
| **Folder upload** | `.htaccess` di `public/uploads/` mencegah eksekusi script dan directory listing |

---

## Akun Demo

Akun berikut dibuat otomatis oleh `database/db_shopease.sql`. Silakan ganti email dan password sesuai kebutuhan Anda.

| Role | Nama | Email | Password |
|---|---|---|---|
| **Admin** | Administrator | `admin@shopease.test` | `Admin123!` |
| **Operator** | Operator Toko | `operator@shopease.test` | `Operator123!` |
| **Customer** | Budi Santoso | `budi@shopease.test` | `Customer123!` |
| **Customer** | Siti Rahmawati | `siti@shopease.test` | `Customer123!` |

---

## Screenshot Aplikasi

### Halaman Home & Katalog
| Home | Katalog Produk |
|---|---|
| ![Halaman Home](<img width="1897" height="907" alt="image" src="https://github.com/user-attachments/assets/1001e6af-6712-4afb-b778-c26945c69c3b" />
) | ![Katalog Produk](<img width="1901" height="908" alt="image" src="https://github.com/user-attachments/assets/efa478b9-8714-43c3-ac29-4185a5028858" />
) |

### Keranjang & Checkout
| Keranjang | Checkout |
|---|---|
| ![Keranjang Belanja](docs/screenshots/cart.png) | ![Checkout](docs/screenshots/checkout.png) |

### Riwayat Pesanan & Upload Pembayaran
| Riwayat Pesanan | Upload Bukti Pembayaran |
|---|---|
| ![Riwayat Pesanan](docs/screenshots/orders.png) | ![Upload Pembayaran](docs/screenshots/payment-upload.png) |

### Dashboard Admin & Grafik
| Dashboard Admin | Grafik Penjualan |
|---|---|
| ![Dashboard Admin](docs/screenshots/admin-dashboard.png) | ![Grafik Penjualan](docs/screenshots/sales-chart.png) |

---

</div>
