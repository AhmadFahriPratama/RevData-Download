# RevData — Download (v6.5.0 — Audit Mastery v16, Fitur F1–F5 & Jeda Kertas Habis)

Repositori publik ini khusus menyediakan **paket unduhan resmi aplikasi desktop RevData untuk Windows (.exe)**. Kode sumber pengembangan tersimpan terpisah pada repositori privat pengembang.

> **Dari Backup iPos menjadi Database Modern + Pembukuan Harian Toko — kustomisasi template tag harga per jenis dengan Code 128B & Undo/Redo, jeda antrean cetak otomatis saat kertas habis, analitik lintas-data `F1–F5`, serta rekapan Excel akhir bulan dalam satu aplikasi.**

## Unduh Versi Terbaru (v6.5.0)

### Aplikasi Windows (direkomendasikan)
- **Installer Windows (.exe):** [RevData-Setup-6.5.0.exe](https://github.com/AhmadFahriPratama/RevData-Download/releases/download/v6.5.0/RevData-Setup-6.5.0.exe) (109.4 MB)
- **SHA-256:** `25faa96a41b917dcdb2e1b332ea3790eca997ed4a9c4b0fbcd1627e9b54407fc`
- **Halaman Rilis GitHub:** https://github.com/AhmadFahriPratama/RevData-Download/releases/tag/v6.5.0

---

## Apa Baru di v6.5.0
- **Skema & Ekstraksi Backup iPos (`VERSI_SKEMA = 16`):** Penambahan model `AkunPerkiraanIpos` (`tbl_perkiraan`, `tbl_acc_sa`), `PotonganReturIpos` (`tbl_rb_hutang`, `tbl_rj_piutang`), serta pelacakan pelunasan konsinyasi `KonsinyasiIpos.terbayarKonsi` (`tbl_byrhutangkonsihd/dt`).
- **Fitur Lintas-Data `F1–F5` (Total 25 Jenis Laporan Ekspor):**
  - `F1` Rekap Arus Kas per Akun & Net Hutang/Piutang/Konsinyasi.
  - `F2` Analisis *Keranjang & Bundling* (*Market Basket*) di Historis.
  - `F3` *Promo Lift & ROI* serta *Radar Kenaikan Harga Beli* di Harga.
  - `F4` Rekonsiliasi otomatis faktur iPos yang belum tercatat (*Auto-Match*) di Mode Pencatatan.
  - `F5` Tambahan 2 laporan ekspor (`arus-kas-akun`, `keranjang-bundling`) sehingga tersedia 25 jenis ekspor XLSX/PDF/MD/TXT.
- **Integritas `R26–R28` & Audit Akurat:** Penambahan 3 aturan integritas baru (`R26–R28`), perbaikan rumus markup `H-4` pada audit harga, dan pengurutan kronologis tren margin.
- **Barcode `Code 128B` & Undo/Redo Studio Tag:** Barcode 1D `Code 128B` yang dapat langsung dipindai pada Pratinjau SVG dan PDF cetak, serta tumpukan Undo/Redo hingga 25 langkah (`Ctrl+Z` / `Ctrl+Y`) pada Editor Kustom.
- **Perbaikan Alur Tag Harga & Jeda Otomatis Antrean Saat Kertas Habis:** Pemantauan status *spooler* Windows (`PAPEROUT` / `JOBINFO1` / `GetPrinter`) dan pemeriksaan *pre-flight* sebelum kirim ke printer untuk menjeda antrean cetak massal otomatis ketika kertas habis atau bermasalah, lengkap dengan tombol manual *Kertas Habis*, ulang batch terakhir, dan *Lanjut Tanpa Ganti*.
- **Mode Pribadi & *Obsidian Minimalist*:** Penutupan nilai uang dengan Mode Pribadi di seluruh modul serta penyelarasan kartu/kontrol monokrom Obsidian.

## Ringkasan Fitur Utama

### 1. Pemisahan Penuh Dual-Database (`revdata.db` ↔ `pencatatan.db`)
- **Mode Analisis Data** (`revdata.db`, `VERSI_SKEMA = 16`) dan **Mode Pencatatan Operasional** (`pencatatan.db`) memakai **dua file SQLite terpisah**.
- Reset data, muat data demo, migrasi skema, maupun impor ulang backup `.i5bu` sama sekali **tidak pernah menimpa atau menghapus data pembukuan toko**.

### 2. Pencetakan Tag Harga Termal Presisi & Tahan Kertas Habis (GDI & ESC/POS)
- Pencocokan otomatis `PaperSize` native driver, jangkar horizontal mutlak `x = 0`, barcode 1D `Code 128B` & QR SVG/PDF, serta deteksi status *spooler* untuk **menjeda antrean otomatis saat kertas printer habis**.
- Antrean terkategori barcode & kemasan untuk *Tag Produk*, *Tag Ganda (Ecer + Pak)*, dan *Label Teks*, dengan template independen per jenis serta Undo/Redo 25 langkah.

### 3. Pembukuan Operasional & Audit Toko Menyeluruh
- Pembukuan selisih nota pembelian (*Auto-Match* faktur iPos), retur barang, setoran kasir, susut/rusak, kas & biaya operasional, hingga ekspor Excel akhir bulan 7-sheet di **Mode Pencatatan**.
- Analisis margin/harga jual fleksibel, audit kasir & *cycle-count* opname, mesin integritas `R1`–`R28`, pemesanan cerdas multi-cabang, *Market Basket*, serta 25 jenis laporan ekspor terpadu.

---

## Riwayat Rilis Sebelumnya
- **v6.4.0:** Editor template tag independen per jenis (EAN-13, Per Pak, Label Teks), analitik 360° kasir/ABC-XYZ/BOM/promo/pelanggan/cabang/konsinyasi, serta 8 laporan ekspor baru.
- **v6.3.0:** Tren margin dinamis lintas rentang, antrean tag terkategori, pemisahan opname beli vs fisik, desain ulang Audit, dan tema monokrom Obsidian.
- **v6.2.0:** Rombakan menyeluruh UI/UX Minimalis Obsidian Dark, grafik *spline*, dan penyederhanaan elemen lintas halaman.
- **v6.1.0:** Pemisahan Dual-DB (`revdata.db` ↔ `pencatatan.db`), perbaikan cetak termal GDI/ESC-POS, dan rombakan UI/UX.
- **v6.0.0:** Arsitektur 2 Mode (*Analisis Data* ↔ *Mode Pencatatan Modern*), Data Mastery iPos, pencarian cepat `Ctrl+K`, & ekspor Excel bulanan 7-sheet.

---

## Cara Pakai Singkat (3 Langkah)
1. Instal dan jalankan **RevData-Setup-6.5.0.exe**, lalu pasang kata sandi aplikasi pertama kali.
2. Dari menu **Beranda → Impor Backup iPos**, pilih file `.i5bu` toko Anda dan jalankan impor lokal (100% offline di PC Anda).
3. Gunakan **Mode Analisis Data** untuk memantau margin, cetak label rak & antrean cetak tahan kertas habis, audit kasir/opname/cabang/pelanggan, serta **Mode Pencatatan** untuk pembukuan harian (*Auto-Match* faktur iPos) dan ekspor Excel 7-sheet di akhir bulan.

> **Privasi & Keamanan:** Seluruh proses baca `.i5bu` dan kedua database SQLite berjalan **100% lokal di komputer Anda**. Pemutakhiran dari versi sebelumnya cukup instal langsung — seluruh data dan catatan pembukuan tersimpan aman.

---

**Balrev Dev** · Repository Source (Privat): github.com/AhmadFahriPratama/RevData