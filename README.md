# SakuKita – Pengelola Anggaran & Transaksi

**SakuKita** adalah aplikasi web sederhana untuk membantu pengguna mengelola keuangan pribadi, mencatat transaksi pemasukan dan pengeluaran, mengatur anggaran, serta memantau perkembangan tabungan dalam satu dashboard.

Aplikasi ini menyediakan ringkasan kondisi keuangan, pengelolaan kategori transaksi, perencanaan anggaran, dan fitur ekspor serta impor data.

## 🚀 Live Demo

**[Buka SakuKita – Live Demo](https://imandaf.github.io/SakuKita/)**

## ✨ Fitur Utama

### 1. Dashboard Keuangan
- Menampilkan ringkasan saldo awal dan saldo akhir.
- Menampilkan total tabungan bulan ini.
- Menghitung peningkatan tabungan.
- Memantau total pendapatan dan pengeluaran.
- Menampilkan penggunaan anggaran.
- Menampilkan pencapaian target pendapatan.
- Menampilkan rincian pengeluaran berdasarkan kategori.
- Menampilkan rincian pendapatan berdasarkan kategori.
- Menampilkan transaksi terkini.

### 2. Manajemen Transaksi
- Menambahkan transaksi baru.
- Mendukung dua jenis transaksi:
  - Pendapatan (Income).
  - Pengeluaran (Expense).
- Menentukan tanggal dan waktu transaksi.
- Menentukan nominal transaksi dalam Rupiah.
- Menambahkan deskripsi transaksi.
- Mengelompokkan transaksi berdasarkan kategori.
- Memfilter transaksi berdasarkan jenis dan kategori.
- Melihat daftar transaksi yang telah dicatat.

### 3. Manajemen Kategori & Anggaran
- Menambahkan kategori pengeluaran.
- Menambahkan kategori pendapatan.
- Menentukan anggaran awal untuk kategori.
- Mengatur rencana anggaran.
- Membandingkan rencana anggaran dengan realisasi aktual.
- Memantau selisih antara anggaran dan penggunaan aktual.

### 4. Export & Import Data
Mendukung pencadangan dan pemulihan data melalui:

| Fitur | Format |
|---|---|
| Export Data | Excel (.xlsx) |
| Export Data | JSON (.json) |
| Import / Restore | Excel (.xlsx) |
| Import / Restore | JSON (.json) |

### 5. Pengelolaan Saldo
- Mengatur saldo awal.
- Memantau saldo akhir.
- Melihat perubahan saldo berdasarkan pendapatan dan pengeluaran.

## 🖥️ Tampilan Aplikasi

Aplikasi memiliki beberapa bagian utama:

| Menu | Fungsi |
|---|---|
| Ringkasan | Dashboard dan statistik keuangan |
| Transaksi | Mengelola pemasukan dan pengeluaran |
| Kategori & Rencana | Mengelola kategori dan anggaran |
| Export Data | Mencadangkan data ke Excel atau JSON |
| Import / Restore | Memulihkan data dari file |

## 🛠️ Teknologi

Project ini disediakan dalam bentuk aplikasi web berbasis HTML.

Teknologi dan library tambahan yang digunakan dapat dilihat pada source code project.

## 📦 Instalasi dan Menjalankan Project

### Persyaratan
- Web browser modern seperti Google Chrome, Firefox, atau Microsoft Edge.
- File source code project.

### Menjalankan secara lokal

1. Clone repository:

   ```bash
   git clone https://github.com/imandaf/SakuKita.git
   ```

2. Masuk ke direktori project:

   ```bash
   cd SakuKita
   ```

3. Buka file `index.html` menggunakan browser.

   Alternatifnya, gunakan extension Live Server pada Visual Studio Code.

## 📂 Struktur Project

```text
SakuKita/
├── index.html
└── README.md
```


## 🎯 Tujuan Project

SakuKita dibuat untuk membantu pengguna:
- Mengelola keuangan pribadi dengan lebih terstruktur.
- Memahami arus kas masuk dan keluar.
- Mengontrol pengeluaran berdasarkan anggaran.
- Menentukan target pendapatan dan tabungan.
- Menyimpan serta mencadangkan data keuangan secara mandiri.

---

**SakuKita – Kelola Keuangan, Rencanakan Masa Depan.**
