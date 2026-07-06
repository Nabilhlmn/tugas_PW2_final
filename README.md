<p align="center">
  <h1 align="center">📚 SISTEM PERPUSTAKAAN LARAVEL</h1>
  <p align="center"><strong>Production-Ready Library Management System</strong></p>
  <p align="center">
    Aplikasi manajemen perpustakaan lengkap yang dibangun dengan <strong>Laravel</strong>, mencakup fitur CRUD buku & anggota, transaksi peminjaman/pengembalian, dashboard analytics, global search, dan laporan transaksi.
  </p>
</p>

---

## 🛠️ Tech Stack

| Teknologi | Keterangan |
|-----------|------------|
| **Laravel** | PHP Framework |
| **MySQL** | Database |
| **Bootstrap 5.3** | CSS Framework |
| **Bootstrap Icons** | Icon Library |
| **Chart.js** | Charts & Analytics |
| **SweetAlert2** | Confirmation Dialogs |
| **Blade** | Template Engine |

---

## ✅ Fitur-Fitur Aplikasi

### 🔐 Authentication & Authorization

```
├─ Login dengan email & password
├─ Register user baru
├─ Logout session management
├─ Middleware protection
└─ Password hashing (bcrypt)
```

Sistem autentikasi lengkap menggunakan Laravel Auth. Setiap halaman dilindungi oleh middleware sehingga hanya user yang sudah login yang dapat mengakses aplikasi.

---

### 📊 Dashboard & Analytics

```
├─ Statistics Cards (8 metrics)
├─ Chart transaksi 6 bulan (Line Chart)
├─ Chart status transaksi (Donut Chart)
├─ Distribusi kategori buku (Pie Chart)
├─ Top 10 buku terpopuler (Bar Chart)
├─ Recent transactions table
└─ Quick action buttons
```

Dashboard menampilkan ringkasan lengkap perpustakaan: total buku, anggota aktif, buku sedang dipinjam, keterlambatan, transaksi hari ini, buku tersedia, total transaksi, dan total denda bulan ini.

![Dashboard & Analytics](dokumentasi/Screenshot%202026-07-06%20192220.png)

---

### 📖 Manajemen Buku

```
├─ Create: Tambah buku baru dengan form lengkap
├─ Read: Daftar & detail buku dengan card view
├─ Update: Edit informasi buku
├─ Delete: Hapus buku (single & batch delete)
├─ Search: Cari buku berdasarkan judul/pengarang
├─ Filter: Filter per kategori (Programming, Database, Web Design, dll)
├─ Export: Export data buku ke CSV
└─ Validation: Form validation lengkap
```

Halaman daftar buku menampilkan statistik (total buku, buku tersedia, buku habis), filter kategori, dan daftar buku dalam tampilan card yang informatif.

![Daftar Buku](dokumentasi/Screenshot%202026-07-06%20192245.png)

**Form Tambah Buku** — Form input lengkap dengan field: kode buku, judul, kategori, pengarang, penerbit, tahun terbit, ISBN, bahasa, harga, stok, dan deskripsi.

![Form Tambah Buku](dokumentasi/Screenshot%202026-07-06%20192318.png)

---

### 👥 Manajemen Anggota

```
├─ Create: Daftar anggota baru dengan auto-generate kode
├─ Read: Daftar & detail anggota dalam tabel
├─ Update: Edit data anggota
├─ Delete: Hapus anggota
├─ Search: Cari berdasarkan nama/email/telepon
├─ Filter: Filter berdasarkan jenis kelamin, status, pekerjaan
├─ Export: Export data anggota ke Excel
├─ Date Picker: Input tanggal lahir
├─ Email Validation: Format & unique
└─ Phone Validation: Regex format Indonesia
```

Halaman daftar anggota menampilkan statistik (total, aktif, nonaktif), fitur pencarian & filter multi-kriteria, dan tabel data anggota yang lengkap.

![Daftar Anggota](dokumentasi/Screenshot%202026-07-06%20192356.png)

**Form Tambah Anggota** — Form input dengan auto-generate kode anggota, validasi email unik, validasi nomor telepon format Indonesia, dan date picker untuk tanggal lahir.

![Form Tambah Anggota](dokumentasi/Screenshot%202026-07-06%20192411.png)

---

### 📝 Transaksi Peminjaman

```
├─ Daftar transaksi dengan filter (status, anggota, tanggal)
├─ Auto-generate kode transaksi (TRX-xxx)
├─ Auto-calculate tanggal kembali (+7 hari)
├─ Update stok buku otomatis (-1 saat pinjam)
├─ Validasi: Stok tersedia & anggota aktif
├─ Alert keterlambatan (badge warning)
└─ Relasi database (FK constraints)
```

Halaman daftar transaksi menampilkan statistik ringkasan, filter multi-kriteria, dan tabel transaksi dengan indikator status (Dipinjam/Dikembalikan) serta peringatan keterlambatan.

![Daftar Transaksi](dokumentasi/Screenshot%202026-07-06%20192512.png)

**Form Peminjaman Buku** — Form peminjaman dengan dropdown anggota (hanya yang aktif), dropdown buku (hanya yang tersedia), tanggal pinjam, dan informasi durasi peminjaman & denda.

![Form Peminjaman Buku](dokumentasi/Screenshot%202026-07-06%20192546.png)

---

### 🔄 Pengembalian Buku

```
├─ Update status → Dikembalikan
├─ Set tanggal dikembalikan
├─ Perhitungan denda otomatis (Rp 5.000/hari)
├─ Update stok buku otomatis (+1)
└─ Alert keterlambatan dengan jumlah hari
```

Fitur pengembalian terintegrasi langsung di halaman detail transaksi. Sistem secara otomatis menghitung denda keterlambatan dan mengembalikan stok buku.

---

### 🔍 Global Search

```
├─ Search box di navigation bar
├─ Search across: Buku, Anggota, Transaksi
├─ Results dalam tabs terpisah
├─ Keyword highlighting
└─ Empty state handling
```

Fitur pencarian global yang dapat diakses dari mana saja melalui search box di navbar. Hasil pencarian ditampilkan dalam tab terpisah untuk setiap kategori (Buku, Anggota, Transaksi).

---

### 📋 Laporan Transaksi

```
├─ Filter: Date range, Status, Anggota
├─ Statistics summary (Total, Dipinjam, Dikembalikan, Total Denda)
├─ Tabel laporan lengkap dengan kolom denda
├─ Print-friendly layout (tombol Cetak)
└─ Export Excel/PDF (optional)
```

Halaman laporan menampilkan ringkasan statistik dalam card berwarna, filter multi-kriteria, dan tabel data transaksi lengkap dengan informasi denda.

![Laporan Transaksi](dokumentasi/Screenshot%202026-07-06%20192625.png)

---

### 🎨 UI/UX Features

```
├─ Responsive design (mobile-friendly)
├─ Flash messages (success/error/warning)
├─ Confirmation dialogs (SweetAlert2)
├─ Loading indicators
├─ Form validation dengan error messages
├─ Bootstrap 5.3 components
└─ Bootstrap Icons
```

Aplikasi dibangun dengan fokus pada pengalaman pengguna yang baik, menggunakan Bootstrap 5.3 untuk desain responsif, SweetAlert2 untuk dialog konfirmasi, dan flash messages untuk feedback setiap aksi.

---

## 🚀 Instalasi & Setup

### Prerequisites
- PHP >= 8.1
- Composer
- MySQL
- Node.js & NPM

### Langkah Instalasi

```bash
# 1. Clone repository
git clone <repository-url>
cd belajar-laravel-app

# 2. Install dependencies
composer install
npm install

# 3. Copy file environment
cp .env.example .env

# 4. Generate application key
php artisan key:generate

# 5. Konfigurasi database di file .env
# DB_DATABASE=nama_database
# DB_USERNAME=root
# DB_PASSWORD=

# 6. Jalankan migrasi & seeder
php artisan migrate --seed

# 7. Build assets
npm run build

# 8. Jalankan server
php artisan serve
```

Akses aplikasi di `http://localhost:8000`

---

## 📁 Struktur Fitur

```
┌─────────────────────────────────────────────────────┐
│      SISTEM PERPUSTAKAAN LARAVEL                    │
│           (Production-Ready System)                 │
├─────────────────────────────────────────────────────┤
│                                                     │
│  ✅ AUTHENTICATION & AUTHORIZATION                  │
│     ├─ Login, Register, Logout                      │
│     ├─ Middleware protection                        │
│     └─ Password hashing (bcrypt)                    │
│                                                     │
│  ✅ MANAJEMEN BUKU (CRUD + Search + Filter)         │
│     ├─ Card view dengan statistik                   │
│     ├─ Filter kategori & Export CSV                 │
│     └─ Form validation lengkap                      │
│                                                     │
│  ✅ MANAJEMEN ANGGOTA (CRUD + Search + Filter)      │
│     ├─ Auto-generate kode anggota                   │
│     ├─ Multi-filter & Export Excel                  │
│     └─ Validasi email & telepon Indonesia           │
│                                                     │
│  ✅ TRANSAKSI PEMINJAMAN                            │
│     ├─ Auto-generate kode & tanggal kembali         │
│     ├─ Update stok otomatis                         │
│     └─ Validasi stok & status anggota               │
│                                                     │
│  ✅ PENGEMBALIAN BUKU                               │
│     ├─ Perhitungan denda otomatis (Rp 5.000/hari)   │
│     └─ Update stok & status otomatis                │
│                                                     │
│  ✅ DASHBOARD & ANALYTICS                           │
│     ├─ 8 statistics cards                           │
│     ├─ 4 chart visualizations                       │
│     └─ Recent transactions & top items              │
│                                                     │
│  ✅ GLOBAL SEARCH                                   │
│     ├─ Search across Buku, Anggota, Transaksi       │
│     └─ Tabbed results & keyword highlighting        │
│                                                     │
│  ✅ LAPORAN TRANSAKSI                               │
│     ├─ Filter, statistik summary, print-friendly    │
│     └─ Tabel lengkap dengan kolom denda             │
│                                                     │
│  ✅ UI/UX                                           │
│     ├─ Bootstrap 5.3 responsive design              │
│     ├─ SweetAlert2 confirmation dialogs             │
│     └─ Flash messages & form validation             │
│                                                     │
└─────────────────────────────────────────────────────┘
```

---

<p align="center">
  Made with ❤️ using Laravel
</p>
