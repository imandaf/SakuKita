# SakuKita

SakuKita adalah aplikasi pengelola anggaran bulanan yang berjalan sepenuhnya di browser. Aplikasi ini membantu mencatat pendapatan dan pengeluaran, mengatur rencana anggaran per kategori, serta melihat ringkasan saldo dan tabungan secara real-time.

## Fitur

- Ringkasan saldo awal, saldo akhir, tabungan bulan ini, dan persentase peningkatan tabungan
- Perbandingan rencana anggaran dengan realisasi transaksi
- Rincian pendapatan dan pengeluaran berdasarkan kategori
- Buku transaksi dengan filter jenis dan kategori
- Tambah, ubah, dan hapus transaksi
- Tambah, ubah rencana, dan hapus kategori
- Tampilan responsif untuk desktop dan mobile
- Penyimpanan otomatis di browser menggunakan `localStorage`
- Fitur reset untuk mengembalikan data ke kondisi awal

## Cara Kerja

Aplikasi menghitung ringkasan dengan rumus berikut:

- **Tabungan bulan ini** = total pendapatan aktual - total pengeluaran aktual
- **Saldo akhir** = saldo awal + tabungan bulan ini
- **Peningkatan tabungan** = tabungan bulan ini / saldo awal x 100%

## Menjalankan Proyek

Karena proyek ini berupa HTML statis, tidak memerlukan instalasi dependensi atau proses build.

### Langsung melalui browser

Buka file `index.html` pada browser.

### Melalui server lokal

```bash
python3 -m http.server 8000
```

Kemudian buka `http://localhost:8000`.

Sebagai alternatif, buka folder proyek menggunakan Live Server atau ekstensi server lokal lainnya.

## Penyimpanan Data

Data disimpan pada browser melalui `localStorage` dengan key:

```text
sakukita_budget_state
```

Data tetap tersimpan setelah halaman dimuat ulang pada browser dan origin yang sama. Menghapus data situs/browser atau menggunakan tombol reset pada aplikasi akan menghapus atau mengembalikan data SakuKita.

## Teknologi

- HTML5
- Tailwind CSS melalui CDN
- JavaScript tanpa framework
- Google Fonts
- Browser `localStorage`

## Struktur Data

Aplikasi menyimpan:

- Saldo awal
- Daftar kategori pengeluaran beserta rencana anggaran
- Daftar kategori pendapatan beserta target
- Daftar transaksi yang berisi tanggal, jumlah, deskripsi, kategori, dan jenis
- Filter transaksi yang aktif

## Struktur Proyek

```text
SakuKita/
└── index.html
```

## Demo

Jika repositori ini diaktifkan GitHub Pages, aplikasi dapat diakses melalui URL Pages repositori pada branch `main`.
