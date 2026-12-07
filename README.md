# RevData — Download (v5.0.0 — Password Aplikasi)

Repositori ini berisi **paket unduhan RevData v5.0.0** — **aplikasi Windows utuh (.exe)** yang mengimpor **file backup resmi iPos (.i5bu)** menjadi **database harga modern** berbasis SQLite/Prisma. v5.0.0 menyederhanakan perlindungan aplikasi: **satu password aplikasi** menggantikan sistem akun pengguna & Mode Kasir Darurat — lebih sederhana, lebih cepat, tanpa pilihan mode saat masuk.

> **Dari Backup iPos menjadi Database Modern — dibuka satu password, semua harga terpantau marginnya, setiap label rak selalu akurat.**

## Unduh

### Aplikasi Windows (direkomendasikan)
- **Installer .exe (langsung):** [RevData-Setup-5.0.0.exe](https://github.com/AhmadFahriPratama/RevData-Download/releases/download/v5.0.0/RevData-Setup-5.0.0.exe) (±109 MB)
- **GitHub Release:** https://github.com/AhmadFahriPratama/RevData-Download/releases/tag/v5.0.0

### Source code
- [RevData-source-v5.0.0.zip](https://github.com/AhmadFahriPratama/RevData-Download/releases/download/v5.0.0/RevData-source-v5.0.0.zip) (±3,1 MB)

## Apa Baru di v5.0.0 — Password Aplikasi

### 1. Satu Password Aplikasi
- Saat pertama dibuka: **Buat Password Aplikasi** (minimal 8 karakter).
- Setiap kali dibuka / dikunci: cukup masukkan password — **tanpa username, tanpa peran, tanpa pilihan mode**.
- Password hanya tersimpan sebagai **hash scrypt** di komputer Anda — teks aslinya tidak pernah disimpan.
- Salah password 5 kali → aplikasi terkunci 5 menit (anti coba-coba).
- Tombol **Kunci Aplikasi** di sidebar: kembali ke layar password tanpa menutup program.

### 2. Password Bisa Diganti
- **Pengaturan › Password Aplikasi** — masukkan password lama, isi yang baru.

### 3. Lupa Password? Ada Jalur Pemulihan
- Buat file bernama `reset-password.flag` di folder `%APPDATA%\RevData\data`, klik **Lupa password?** di layar password → password dihapus, buat yang baru saat aplikasi dibuka lagi.

### 4. Modul Kasir Darurat Dilepas
- Modul pencatatan penjualan darurat (v4.1.0) dihapus — aplikasi fokus sebagai **database harga, stok, dan audit**.

### 5. Perbaikan Penting Sesi (bug v4.x)
- Masalah **"Server merespons dengan status 401"** pada aplikasi terpasang diperbaiki dari akarnya: kunci sesi kini dibuat **stabil per-installasi** — API selalu merespons setelah masuk.

---

## Fitur Inti (tetap)
- **Impor backup iPos .i5bu** — parser TypeScript murni: 104 tabel dibaca < 1 detik, **100% lokal** (tidak ada data keluar).
- **Produk** — katalog, stok, barcode (EAN-13, ECER-PK), barang pak/kemasan.
- **Harga & Profit** — level harga 2–6 (nama diatur lewat Pengaturan), harga pak eksplisit per level, harga jumlah dengan margin per tier.
- **Riwayat Beli + Pemasok** — timeline harga pokok, kartu stok FIFO, HPP aktual.
- **Aktivitas** — log iPos: timeline, kasir (nota dipulihkan termasuk yang dihapus), opname, pengguna + matriks hak akses.
- **Tag Harga** — 4 kategori barcode (EAN-13 / ECER-PAK / Gabungan / Tanpa Barcode), pratinjau 1:1, sejarah cetak, thermal pasti keluar kertas.
- **Audit Data** — 20 cek dalam 5 keluarga + ekspor CSV.
- **Integritas** — 14 aturan anti-kecurangan, skor berlabel Aman→Kritis, dialog bukti.
- **Laporan & Pemesanan** — ekspor, analitik, draf pesanan stok.
- **Tema Tinta-Kertas** — monokrom hitam-putih, Mode Terang & Gelap, loading kerangka.

## Cara Pakai (3 langkah)
1. Buka iPos → menu **Backup** → buat backup (file `.i5bu`).
2. Buka RevData → **Beranda → Impor Backup iPos** → pilih file → Analisa → Impor.
3. Semua modul terisi otomatis: Produk, Harga, Riwayat Beli, Aktivitas, Pemasok, Label, Audit, Laporan.

> Privasi: file backup dibaca sepenuhnya di komputer Anda. Tidak ada data yang dikirim ke internet. Password user di backup **dibuang saat parsing** dan tidak pernah tersimpan.

> Pemutakhiran dari v4.x: cukup instal di atasnya — **data tetap utuh**. Sesi lama tidak berlaku; buat password aplikasi baru saat pertama dibuka.

---

**Balrev Dev** · Repo privat: github.com/AhmadFahriPratama/RevData
