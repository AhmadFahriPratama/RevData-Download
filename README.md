# RevData — Download (v6.3.0 — UI/UX Minimalis Obsidian & Tag Harga Terkategori)

Repositori publik ini khusus menyediakan **paket unduhan resmi aplikasi desktop RevData untuk Windows (.exe)**. Kode sumber pengembangan tersimpan terpisah pada repositori privat pengembang.

> **Dari Backup iPos menjadi Database Modern + Pembukuan Harian Toko — analisis margin fleksibel, audit kasir/opname terpisah pembelian, tag harga terkategori, dan rekapan Excel akhir bulan dalam satu aplikasi.**

## Unduh Versi Terbaru (v6.3.0)

### Aplikasi Windows (direkomendasikan)
- **Installer Windows (.exe):** [RevData-Setup-6.3.0.exe](https://github.com/AhmadFahriPratama/RevData-Download/releases/download/v6.3.0/RevData-Setup-6.3.0.exe) (109.3 MB)
- **SHA-256:** `826fa85f80e001a8017b57e79d82bee5dc8c95124ae701a4ddaad9a961483709`
- **Halaman Rilis GitHub:** https://github.com/AhmadFahriPratama/RevData-Download/releases/tag/v6.3.0

---

## Apa Baru di v6.3.0
- **Tren Margin Dinamis (Beranda):** Pengaturan rentang grafik tren margin berdasar **Hari, Minggu, Bulan, atau Tahun** dengan pilihan cepat dan input periode kustom.
- **Tag Harga & Antrean Terkategori:** Pemisahan antrean cetak ke kategori **EAN-13**, **Ecer / Pak**, **Gabungan**, dan **Tanpa Barcode** plus filter kemasan (*Eceran* / *Ada Pak*), deteksi format cetak otomatis, serta tombol segarkan printer.
- **Pemisahan Opname vs Pembelian:** Analitik Opname pada modul **Aktivitas** kini memisahkan stok masuk dari **Pembelian Pemasok (BL)** vs **Koreksi Opname Masuk (OP +)**.
- **Desain Ulang Total Audit Data:** Workspace *split-pane master-detail* dengan kartu keluarga temuan dan tabel bukti per baris.
- **Branding, Loading & Installer Monokrom Obsidian:** Logo baru, layar splash Electron, layar kunci/onboarding/setup, serta bitmap installer NSIS Windows diselaraskan serba monokrom hitam-putih.
- **UI Bersih & Tombol Seragam:** Penyederhanaan teks pada **Pencatatan** dan penyeragaman tombol `rounded-lg` di seluruh halaman.

## Ringkasan Fitur Utama

### 1. Pemisahan Penuh Dual-Database (`revdata.db` ↔ `pencatatan.db`)
- **Mode Analisis Data** (`revdata.db`) dan **Mode Pencatatan Operasional** (`pencatatan.db`) memakai **dua file SQLite terpisah**.
- Reset data, muat data demo, migrasi skema (`VERSI_SKEMA = 14`), maupun impor ulang backup `.i5bu` sama sekali **tidak pernah menimpa atau menghapus data pembukuan toko**.

### 2. Pencetakan Tag Harga Termal Presisi (GDI & ESC/POS)
- Pencocokan otomatis `PaperSize` native driver dan jangkar horizontal mutlak `x = 0` untuk lebar kertas roll/fallback A4 agar label tercetak tepat di area kertas.
- Antrean terkategori barcode & kemasan untuk *Tag Produk*, *Tag Ganda (Ecer + Pak)*, dan *Label Teks*, lengkap dengan binarisasi monokrom & diagnostik ESC/POS / GDI.

### 3. Pembukuan Operasional & Audit Toko Menyeluruh
- Pembukuan selisih nota pembelian, retur barang, setoran kasir, susut/rusak, kas & biaya operasional, hingga ekspor Excel akhir bulan 7-sheet di **Mode Pencatatan**.
- Analisis margin/harga jual fleksibel, audit kasir & *cycle-count* opname, mesin integritas `R1`–`R18`, serta pemesanan & laporan stok mati.

---

## Riwayat Rilis Sebelumnya
- **v6.2.0:** Rombakan menyeluruh UI/UX Minimalis Obsidian Dark, grafik *spline*, dan penyederhanaan elemen lintas halaman.
- **v6.1.1:** Pembersihan berkas riset/skrip sementara, verifikasi TypeScript & ESLint `0 errors, 0 warnings`, & build installer.
- **v6.1.0:** Pemisahan Dual-DB (`revdata.db` ↔ `pencatatan.db`), perbaikan cetak termal GDI/ESC-POS, brand & rombakan UI/UX.
- **v6.0.0:** Arsitektur 2 Mode (*Analisis Data ↔ Mode Pencatatan Modern*), Data Mastery iPos, pencarian cepat `Ctrl+K`, & ekspor Excel bulanan 7-sheet.

---

## Cara Pakai Singkat (3 Langkah)
1. Instal dan jalankan **RevData-Setup-6.3.0.exe**, lalu pasang kata sandi aplikasi pertama kali.
2. Dari menu **Beranda → Impor Backup iPos**, pilih file `.i5bu` toko Anda dan jalankan impor lokal (100% offline di PC Anda).
3. Gunakan **Mode Analisis Data** untuk memantau margin, cetak label rak, audit kasir/opname, serta **Mode Pencatatan** untuk pembukuan harian dan ekspor Excel 7-sheet di akhir bulan.

> **Privasi & Keamanan:** Seluruh proses baca `.i5bu` dan kedua database SQLite berjalan **100% lokal di komputer Anda**. Pemutakhiran dari versi sebelumnya cukup instal langsung — seluruh data dan catatan pembukuan tersimpan aman.

---

**Balrev Dev** · Repository Source (Privat): github.com/AhmadFahriPratama/RevData