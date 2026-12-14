# RevData — Download (v6.4.0 — Editor Tag Per Jenis & Analitik Maksimal iPos)

Repositori publik ini khusus menyediakan **paket unduhan resmi aplikasi desktop RevData untuk Windows (.exe)**. Kode sumber pengembangan tersimpan terpisah pada repositori privat pengembang.

> **Dari Backup iPos menjadi Database Modern + Pembukuan Harian Toko — kustomisasi penuh template tag harga per jenis, analitik laba kasir/ABC-XYZ/BOM/pelanggan/cabang menyeluruh, dan rekapan Excel akhir bulan dalam satu aplikasi.**

## Unduh Versi Terbaru (v6.4.0)

### Aplikasi Windows (direkomendasikan)
- **Installer Windows (.exe):** [RevData-Setup-6.4.0.exe](https://github.com/AhmadFahriPratama/RevData-Download/releases/download/v6.4.0/RevData-Setup-6.4.0.exe) (109.3 MB)
- **SHA-256:** `6ebf0cb54a41c637913e9b24e542d5a3e7845dd28b49567e9ba51df343b0a669`
- **Halaman Rilis GitHub:** https://github.com/AhmadFahriPratama/RevData-Download/releases/tag/v6.4.0

---

## Apa Baru di v6.4.0
- **Editor Template Tag Harga Independen Per Jenis:** Template aktif tersimpan terpisah untuk **EAN-13 (Produk)**, **Per Pak / Ecer-Pak & Gabungan**, serta **Satuan / Label Teks**, lengkap dengan 13 elemen bebas (toko, rak/FEFO, syarat bakul, promo non-harga, `hargaPakLevelJson`), editor 2-blok penuh, kotak tempel stiker iPos, pratinjau langsung data terpilih, serta paritas presisi SVG ↔ PDF ↔ GDI/ESC-POS.
- **Laba Realisasi Kasir & Peta Jam Sibuk (Aktivitas):** Peringkat laba kotor/margin, nilai struk rata-rata, dan anomali per kasir plus matriks jam sibuk WIB per hari.
- **Arus Beli vs Jual, ABC-XYZ & Audit Retur (Historis):** Klasifikasi Pareto ABC × stabilitas XYZ, performa omzet/laba/turnover per kategori & merek, grafik perbandingan beli vs jual harian, dan daftar SKU retur tertinggi.
- **Kapasitas Rakit BOM & Kalender Promo (Harga):** Hitung batas maksimal paket rakitan dari stok komponen (*bottleneck*) serta jadwal dan realisasi omzet/margin promo dari nota POS (plus dukungan target `grupPelanggan`).
- **Pelanggan 360° & Akuntabilitas Salesman (Pelanggan):** Drawer profil lengkap RFM, SKU terfavorit, net saldo deposit, piutang/kasir, dan retur per pelanggan, ditambah skor omzet vs komisi & piutang >60h salesman.
- **Pemasok 360°, Stok Multi-Cabang & Konsinyasi (Pemesanan/Pemasok):** Aging hutang pembelian, retur beli, saldo deposit pemasok, fill-rate & lead-time PO, valuasi stok & saran mutasi penyeimbang antar cabang, log transfer `TR`, serta sell-through konsinyasi.
- **8 Jenis Laporan Ekspor Baru & Perbaikan Data Backup:** Tambahan ekspor XLSX/PDF/MD/TXT (`piutang-pelanggan`, `hutang-pemasok`, `stok-cabang`, `retur-penjualan`, `komisi-sales`, `konsinyasi`, `mutasi-kas`, `performa-kategori-abc`), perbaikan bug `pemasokAlternatifJson`/`pesanan`/`audit`, dan 6 kartu prioritas lintas modul di Beranda.

## Ringkasan Fitur Utama

### 1. Pemisahan Penuh Dual-Database (`revdata.db` ↔ `pencatatan.db`)
- **Mode Analisis Data** (`revdata.db`, `VERSI_SKEMA = 15`) dan **Mode Pencatatan Operasional** (`pencatatan.db`) memakai **dua file SQLite terpisah**.
- Reset data, muat data demo, migrasi skema, maupun impor ulang backup `.i5bu` sama sekali **tidak pernah menimpa atau menghapus data pembukuan toko**.

### 2. Pencetakan Tag Harga Termal Presisi (GDI & ESC/POS)
- Pencocokan otomatis `PaperSize` native driver dan jangkar horizontal mutlak `x = 0` untuk lebar kertas roll/fallback A4 agar label tercetak tepat di area kertas.
- Antrean terkategori barcode & kemasan untuk *Tag Produk*, *Tag Ganda (Ecer + Pak)*, dan *Label Teks*, dengan template terpisah per jenis yang bebas dikustomisasi.

### 3. Pembukuan Operasional & Audit Toko Menyeluruh
- Pembukuan selisih nota pembelian, retur barang, setoran kasir, susut/rusak, kas & biaya operasional, hingga ekspor Excel akhir bulan 7-sheet di **Mode Pencatatan**.
- Analisis margin/harga jual fleksibel, audit kasir & *cycle-count* opname, mesin integritas `R1`–`R25`, pemesanan cerdas multi-cabang, serta pusat laporan ekspor terpadu.

---

## Riwayat Rilis Sebelumnya
- **v6.3.0:** Tren margin dinamis lintas rentang, antrean tag terkategori, pemisahan opname beli vs fisik, desain ulang Audit, dan tema monokrom Obsidian.
- **v6.2.0:** Rombakan menyeluruh UI/UX Minimalis Obsidian Dark, grafik *spline*, dan penyederhanaan elemen lintas halaman.
- **v6.1.0:** Pemisahan Dual-DB (`revdata.db` ↔ `pencatatan.db`), perbaikan cetak termal GDI/ESC-POS, dan rombakan UI/UX.
- **v6.0.0:** Arsitektur 2 Mode (*Analisis Data ↔ Mode Pencatatan Modern*), Data Mastery iPos, pencarian cepat `Ctrl+K`, & ekspor Excel bulanan 7-sheet.

---

## Cara Pakai Singkat (3 Langkah)
1. Instal dan jalankan **RevData-Setup-6.4.0.exe**, lalu pasang kata sandi aplikasi pertama kali.
2. Dari menu **Beranda → Impor Backup iPos**, pilih file `.i5bu` toko Anda dan jalankan impor lokal (100% offline di PC Anda).
3. Gunakan **Mode Analisis Data** untuk memantau margin, cetak label rak, audit kasir/opname/cabang/pelanggan, serta **Mode Pencatatan** untuk pembukuan harian dan ekspor Excel 7-sheet di akhir bulan.

> **Privasi & Keamanan:** Seluruh proses baca `.i5bu` dan kedua database SQLite berjalan **100% lokal di komputer Anda**. Pemutakhiran dari versi sebelumnya cukup instal langsung — seluruh data dan catatan pembukuan tersimpan aman.

---

**Balrev Dev** · Repository Source (Privat): github.com/AhmadFahriPratama/RevData