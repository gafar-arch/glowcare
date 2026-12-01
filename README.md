# GlowCare — E-Commerce Skincare Website (Laravel 11/12 + MySQL)

Proyek website katalog dan e-commerce toko skincare **GlowCare** yang telah dimigrasi dan dibangun menggunakan **Laravel** dan **MySQL**.

---

## 🌟 Fitur Utama

### 🛒 Frontend Publik
- **Landing Page (`/`)**: Hero banner kecantikan, grid kategori, produk fresh picks terbaru.
- **Katalog Produk (`/products`)**: Pencarian nama produk & merek (`?q=`), filter kategori (`?category=`), pagination dinamis.
- **Detail Produk (`/products/{id}`)**: Informasi lengkap produk:
  - Brand, Isi / Ukuran Bersih, Jenis Kulit yang Cocok, Nomor BPOM
  - Komposisi / *Ingredients*
  - Cara Pemakaian Rutin
  - Status ketersediaan stok
  - **Pesan Otomatis via WhatsApp**: Generate pesan order terformat dengan nama produk dan harga.
  - Rekomendasi produk sejenis di kategori yang sama.
- **Tentang Kami (`/about`)**: Profil toko, visi, misi, dan nilai brand GlowCare.

### 🔐 Panel Administrator (`/admin`)
- **Autentikasi Aman**: Login dengan proteksi CSRF, Session Fixation (`session_regenerate_id`), dan BCRYPT hashing.
- **Dashboard Metrik**: Ringkasan jumlah produk, jumlah kategori, total unit stok, dan jumlah admin.
- **Manajemen Kategori (`/admin/categories`)**:
  - Tambah kategori baru dengan deskripsi.
  - Edit nama dan deskripsi kategori.
  - Hapus kategori (dilengkapi proteksi foreign key restrict jika masih ada produk).
- **Manajemen Produk (`/admin/products`)**:
  - CRUD Produk lengkap dengan input skincare: BPOM, ukuran, jenis kulit, ingredients, petunjuk pemakaian.
  - Upload foto produk (JPG, PNG, WEBP maks. 3 MB) ke disk `public` via Storage.
  - **Auto-Cleanup File**: Foto lama otomatis terhapus dari server saat foto diganti atau produk dihapus (mencegah file sampah).
  - Pencarian produk dan pagination.

---

## ⚙️ Kredensial & Konfigurasi

### Akun Administrator Demo
- **URL Login**: `http://127.0.0.1:8000/login`
- **Username**: `admin` (atau email `admin@glowcare.test`)
- **Password**: `password`

### Database MySQL
- **Host**: `127.0.0.1:3306`
- **Database**: `glowcare2`
- **User**: `root`
- **Password**: `root`

### Kontak WhatsApp Pemesanan
Dikonfigurasi di file `.env`:
```env
WHATSAPP_NUMBER=6281234567890
```

---

## 🚀 Cara Menjalankan Project

1. Pastikan Laragon dan service MySQL aktif.
2. Buka terminal di folder `d:\laragon\www\Glowcare\Glowcare2`.
3. Jalankan server lokal:
   ```bash
   php artisan serve
   ```
4. Buka di browser:
   - Toko Publik: [http://127.0.0.1:8000](http://127.0.0.1:8000)
   - Panel Admin: [http://127.0.0.1:8000/admin](http://127.0.0.1:8000/admin)
