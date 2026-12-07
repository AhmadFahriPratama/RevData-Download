# RevData — Download (v5.0.1 — Cetak Thermal Pasti Keluar & Data Jujur)

Repositori ini berisi **paket unduhan RevData v5.0.1** — **aplikasi Windows utuh (.exe)** yang mengimpor **file backup resmi iPos (.i5bu)** menjadi **database harga modern** berbasis SQLite/Prisma. v5.0.1 menuntaskan dua keluhan utama pengguna: **cetak tag harga yang tidak keluar kertas** pada printer termal murah, dan **angka yang terasa tidak sinkron dengan iPos**.

> **Dari Backup iPos menjadi Database Modern — dibuka satu password, semua harga terpantau marginnya, setiap label rak selalu akurat.**

## Unduh

### Aplikasi Windows (direkomendasikan)
- **Installer .exe (langsung):** [RevData-Setup-5.0.1.exe](https://github.com/AhmadFahriPratama/RevData-Download/releases/download/v5.0.1/RevData-Setup-5.0.1.exe) (±109 MB)
- **GitHub Release:** https://github.com/AhmadFahriPratama/RevData-Download/releases/tag/v5.0.1

### Source code
- [RevData-source-v5.0.1.zip](https://github.com/AhmadFahriPratama/RevData-Download/releases/download/v5.0.1/RevData-source-v5.0.1.zip) (±3,1 MB)

## Apa Baru di v5.0.1 — Cetak Pasti Keluar & Data Jujur

### 1. Cetak Tag Harga Diperbaiki Total — Jalur ESC/POS RAW
- **Lama:** printer termal murah (POS-58 / X58BT / Xprinter) sering *membisukan* job cetak — spooler membuangnya **tanpa kertas dan tanpa galat**, padahal self-test printer normal.
- **Kini:** RevData mengirim byte **ESC/POS mentah langsung ke spooler Windows** (datatype RAW, standar industri POS) — hasil cetak **identik dengan pratinjau PDF 1:1**, raster presisi 384 dot (POS-58) / 576 dot (POS-80).
- **Punya jalur cadangan:** bila driver menolak RAW, cetak jatuh otomatis ke jalur PDF — *selalu* ada jalur yang bekerja.
- Panel **Uji Cetak** baru di modul Tag: verifikasi printer tanpa perlu kertas tag sungguhan.

### 2. Barcode Korup iPos Direparasi Otomatis
- Backup iPos terkadang menyimpan barcode seperti `20593745931NaN` — sisa perhitungan check digit yang gagal di mesin iPos. Selama ini angka itu ikut terbawa sehingga barcode di RevData **berbeda dengan harapan**.
- Kini bagian digit aslinya **dipulihkan otomatis** saat impor (suffix `NaN`/`undefined` dibuang), barcode lama yang korup diperbarui saat impor ulang, dan audit **I-3** menerima bentuk barcode internal ECER iPos (numerik 9–14 digit) sesuai kenyataan data.

### 3. Umur Data Ditampilkan Jujur — Tidak Lagi "Terasa Tidak Sinkron"
- Aplikasi tidak bisa tahu kondisi iPos *sekarang* — yang bisa dijamin hanyalah tanggal data backup terakhir yang diimpor.
- Klaim "**Database terkini**" yang menyesatkan diganti strip "**Data iPos per <tanggal>**" di Beranda dan Harga + pengingat: *harga iPos berubah setelah tanggal itu? Impor ulang backup terbaru.*

---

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
- **Tag Harga** — 4 kategori barcode (EAN-13 / ECER-PAK / Gabungan / Tanpa Barcode), pratinjau 1:1, sejarah cetak, **cetak termal ESC/POS RAW pasti keluar kertas**.
- **Audit Data** — 20 cek dalam 5 keluarga + ekspor CSV.
- **Integritas** — 14 aturan anti-kecurangan, skor berlabel Aman→Kritis, dialog bukti.
- **Laporan & Pemesanan** — ekspor, analitik, draf pesanan stok.
- **Tema Tinta-Kertas** — monokrom hitam-putih, Mode Terang & Gelap, loading kerangka.

## Cara Pakai (3 langkah)
1. Buka iPos → menu **Backup** → buat backup (file `.i5bu`).
2. Buka RevData → **Beranda → Impor Backup iPos** → pilih file → Analisa → Impor.
3. Semua modul terisi otomatis: Produk, Harga, Riwayat Beli, Aktivitas, Pemasok, Label, Audit, Laporan.

> Privasi: file backup dibaca sepenuhnya di komputer Anda. Tidak ada data yang dikirim ke internet. Password user di backup **dibuang saat parsing** dan tidak pernah tersimpan.

> Pemutakhiran dari v4.x / v5.0.0: cukup instal di atasnya — **data tetap utuh**. Pengguna v5.0.0 tidak perlu mengatur ulang password aplikasi.

---

**Balrev Dev** · Repo privat: github.com/AhmadFahriPratama/RevData
