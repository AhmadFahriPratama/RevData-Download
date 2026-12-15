# RevData — Download (v6.6.0 — Cetak GDI Vektor Ala iPos & Upgrade Tag Harga)

Repositori publik ini khusus menyediakan **paket unduhan resmi aplikasi desktop RevData untuk Windows (.exe)**. Kode sumber pengembangan tersimpan terpisah pada repositori privat pengembang.

> **Dari Backup iPos menjadi Database Modern + Pembukuan Harian Toko — engine cetak Windows Native GDI Vektor ala iPos yang menuntaskan bug kertas putih termal, workspace Tag Harga lengkap (Scan Cepat `/`, Tata Letak Kertas, Riwayat & Starter Template), jeda otomatis kertas habis, analitik `F1–F5`, serta ekspor Excel bulanan dalam satu aplikasi.**

## Unduh Versi Terbaru (v6.6.0)

### Aplikasi Windows (direkomendasikan)
- **Installer Windows (.exe):** [RevData-Setup-6.6.0.exe](https://github.com/AhmadFahriPratama/RevData-Download/releases/download/v6.6.0/RevData-Setup-6.6.0.exe) (109.4 MB)
- **SHA-256:** `92a4e7565c1fc9bb89fcff475fe4402ddd6f854171b1099162912da66c653083`
- **Halaman Rilis GitHub:** https://github.com/AhmadFahriPratama/RevData-Download/releases/tag/v6.6.0

---

## Apa Baru di v6.6.0
- **Engine Cetak Baru Windows Native GDI Vektor (`Ala iPos`):** Menggambar teks, bingkai, pill, serta barcode EAN-13 & Code 128B langsung dalam satuan milimeter melalui `System.Drawing.Graphics` (`GraphicsUnit.Millimeter`, `SingleBitPerPixelGridFit`), sekaligus upgrade fallback GDI ke `StretchDIBits` 1-bit monokrom dan pemilihan `PaperSize` native driver (`RawKind > 0`) agar driver termal 203 DPI (`iWare`, `POS-58`, `Xprinter`) tidak lagi mengeluarkan kertas putih kosong.
- **Perbaikan Kritis Jembatan Desktop (`preload.cjs`):** Menyertakan `src/preload.cjs` ke konfigurasi `app.asar` desktop (`window.revdata` aktif penuh pada aplikasi hasil instalasi `.exe`), lengkap dengan deteksi spesifikasi driver & spooler live (`bacaInfoPrinterWindows` + `bacaStatusSpooler`) dan kalibrasi geser posisi `X/Y (-8..+8 mm)`.
- **Perbaikan ESC/POS & Raster PDF:** Pemecahan blok `GS v 0` diturunkan menjadi `32` baris (aman buffer 2–4 KB), perataan horizontal disatukan ke piksel bitmap tanpa perintah `GS L`, dan raster roll PDF disesuaikan ke `203 DPI`.
- **Peningkatan Halaman Tag Harga & Editor Template:**
  - Bilah **Scan Barcode / SKU Cepat** lintas kategori (pintasan `/`), tombol **Edit Desain** 1-klik, dan dialog **Riwayat Cetak** (50 cetakan terakhir + *Pilih Ulang*).
  - **Salinan kustom per produk** langsung di pita terpilih, pratinjau **Tata Letak Kertas** (strip roll 58/80 mm & grid lembar A4), ekspor batch **Unduh PDF**, filter pemilih produk `Stok > 0` & `Belum Dicetak`, diagnostik **TEST GDI VEKTOR**, serta **Starter Cepat** 1-klik per jenis template (`Produk/EAN`, `Per Pak/Ganda`, `Satuan/Teks`).

## Ringkasan Fitur Utama

### 1. Pemisahan Penuh Dual-Database (`revdata.db` ↔ `pencatatan.db`)
- **Mode Analisis Data** (`revdata.db`, `VERSI_SKEMA = 16`) dan **Mode Pencatatan Operasional** (`pencatatan.db`) memakai **dua file SQLite terpisah**.
- Reset data, muat data demo, migrasi skema, maupun impor ulang backup `.i5bu` sama sekali **tidak pernah menimpa atau menghapus data pembukuan toko**.

### 2. Pencetakan Tag Harga Termal Presisi & Tahan Kertas Habis (GDI Vektor & ESC/POS)
- Mesin cetak desktop 3 mode (**GDI Vektor Native ala iPos**, **GDI Gambar 1-Bit**, dan **ESC/POS RAW**), kalibrasi geser `X/Y`, pencocokan otomatis form driver termal, barcode 1D `Code 128B` & `EAN-13`, serta deteksi status *spooler* untuk **menjeda antrean otomatis saat kertas printer habis**.
- Antrean terkategori barcode & kemasan untuk *Tag Produk*, *Tag Ganda (Ecer + Pak)*, dan *Label Teks*, dengan template independen, *Starter Cepat*, serta Undo/Redo 25 langkah.

### 3. Pembukuan Operasional & Audit Toko Menyeluruh
- Pembukuan selisih nota pembelian (*Auto-Match* faktur iPos), retur barang, setoran kasir, susut/rusak, kas & biaya operasional, hingga ekspor Excel akhir bulan 7-sheet di **Mode Pencatatan**.
- Analisis margin/harga jual fleksibel, audit kasir & *cycle-count* opname, mesin integritas `R1`–`R28`, pemesanan cerdas multi-cabang, *Market Basket*, serta 25 jenis laporan ekspor terpadu.

---

## Riwayat Rilis Sebelumnya
- **v6.5.0:** Audit Mastery v16 (`tbl_perkiraan`, potong retur, konsinyasi), analitik lintas-data `F1–F5` (25 ekspor), integritas `R26–R28`, Code 128B, Undo/Redo, & jeda antrean otomatis saat kertas habis.
- **v6.4.0:** Editor template tag independen per jenis (EAN-13, Per Pak, Label Teks), analitik 360° kasir/ABC-XYZ/BOM/promo/pelanggan/cabang/konsinyasi, serta 8 laporan ekspor baru.
- **v6.3.0:** Tren margin dinamis lintas rentang, antrean tag terkategori, pemisahan opname beli vs fisik, desain ulang Audit, dan tema monokrom Obsidian.
- **v6.2.0:** Rombakan menyeluruh UI/UX Minimalis Obsidian Dark, grafik *spline*, dan penyederhanaan elemen lintas halaman.
- **v6.1.0:** Pemisahan Dual-DB (`revdata.db` ↔ `pencatatan.db`), perbaikan cetak termal GDI/ESC-POS, dan rombakan UI/UX.
- **v6.0.0:** Arsitektur 2 Mode (*Analisis Data* ↔ *Mode Pencatatan Modern*), Data Mastery iPos, pencarian cepat `Ctrl+K`, & ekspor Excel bulanan 7-sheet.

---

## Cara Pakai Singkat (3 Langkah)
1. Instal dan jalankan **RevData-Setup-6.6.0.exe**, lalu pasang kata sandi aplikasi pertama kali.
2. Dari menu **Beranda → Impor Backup iPos**, pilih file `.i5bu` toko Anda dan jalankan impor lokal (100% offline di PC Anda).
3. Gunakan **Mode Analisis Data** untuk memantau margin, cetak label rak GDI Vektor & antrean cetak tahan kertas habis, audit kasir/opname/cabang/pelanggan, serta **Mode Pencatatan** untuk pembukuan harian (*Auto-Match* faktur iPos) dan ekspor Excel 7-sheet di akhir bulan.

> **Privasi & Keamanan:** Seluruh proses baca `.i5bu` dan kedua database SQLite berjalan **100% lokal di komputer Anda**. Pemutakhiran dari versi sebelumnya cukup instal langsung — seluruh data dan catatan pembukuan tersimpan aman.

---

**Balrev Dev** · Repository Source (Privat): github.com/AhmadFahriPratama/RevData
