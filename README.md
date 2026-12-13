# RevData — Download (6.0.0 — Data Mastery & Mode Pencatatan Modern)

Repositori publik ini khusus menyediakan **paket unduhan resmi aplikasi desktop RevData untuk Windows (.exe)**. Kode sumber pengembangan tersimpan terpisah pada repositori privat pengembang.

> **Dari Backup iPos menjadi Database Modern + Pembukuan Harian Toko — analisis margin, audit kasir/opname, tag harga presisi, dan rekapan Excel akhir bulan dalam satu aplikasi.**

## Unduh Versi Terbaru (6.0.0)

### Aplikasi Windows (direkomendasikan)
- **Installer Windows (.exe):** [RevData-Setup-6.0.0.exe](https://github.com/AhmadFahriPratama/RevData-Download/releases/download/v6.0.0/RevData-Setup-6.0.0.exe) (±107 MB)
- **Halaman Rilis GitHub:** https://github.com/AhmadFahriPratama/RevData-Download/releases/tag/v6.0.0

---

## Apa Baru di 6.0.0 — Data Mastery & Mode Pencatatan Modern

### 1. Arsitektur 2 Mode: Mode Analisis Data ↔ Mode Pencatatan
- Beralih mode kapan saja melalui **Mode Switcher** di bagian atas aplikasi:
  - **Mode Analisis Data:** seluruh modul analitik iPos (*Beranda, Produk, Harga & Profit, Riwayat Beli, Data Historis, Aktivitas, Pemasok & Pelanggan, Tag Harga, Pemesanan, Audit Data, Integritas, Laporan*).
  - **Mode Pencatatan Modern:** buku catatan operasional harian yang rapi (*tersimpan terpisah dan **aman dari re-impor backup .i5bu**)*:
    1. **Ringkasan & Ekspor Bulanan:** pantauan cepat klaim/retur/kasbon terbuka dalam 1 bulan.
    2. **Nota Beli vs Sistem:** tarik otomatis total faktur pembelian dari iPos vs total kertas nota fisik, lengkap dengan **sub-tabel rincian barang** (*barang kurang, lebih, salah hitung nota, pembulatan, harga beda*).
    3. **Pencatatan Retur:** catat retur ke pemasok & dari pelanggan hingga tuntas.
    4. **Setoran Kasir:** cocokkan setoran uang fisik & non-tunai/QRIS dengan sesi laci kasir iPos.
    5. **Rusak, Expired & Pakai Sendiri:** hitung otomatis beban HPP modal beserta batch FEFO terkait.
    6. **Biaya Operasional & Kasbon:** catat pengeluaran toko harian dan pelacakan kasbon karyawan.
- **Ekspor Rekapan Bulanan Excel 7-Sheet:** unduh workbook .xlsx rapi siap arsip & audit tutup buku di akhir bulan.

### 2. Data Mastery Lintas-Tabel & Navigasi 360°
- **Pencarian Global (Ctrl+K):** lompat cepat ke Produk, Pemasok, Pelanggan, Nota Kasir, PO iPos, atau Catatan Nota Beli.
- **Harga & Profit:** perhitungan HPP komponen rakitan (**BOM Rakitan**), deteksi promo aktif yang menggerus margin, & kalkulasi margin efektif pasca-promo.
- **Pemesanan & Pengadaan:** saran reorder otomatis memotong **PO terbuka iPos**, memberi saran **mutasi stok antar cabang** sebelum pesan ke vendor, *fulfillment rate* pemasok, serta pengingat potongan **Klaim Nota & Retur Terbuka**.
- **Kasir, Pelanggan & Integritas (R22–R25):** rumus rekonsiliasi laci shift presisi, audit **Jurnal Akuntansi tak seimbang**, tab **Deposit Mitra** & **Komisi Sales**, linimasa **Jejak SKU 360°**, serta tombol 1-klik **Antrekan Tag Clearance** dari daftar FEFO & Dead Stock ke modul Tag Harga.

---

## Riwayat Rilis Sebelumnya
- **5.4.0:** Dukungan Native GDI PaperSize untuk printer termal iWare/POS-58, rekonsiliasi laci shift, pelanggan & piutang aging, promo otomatis pada Tag Harga, FEFO batch kedaluwarsa, stok multi-cabang, dan urutan lokasi rak.
- **5.3.1:** Perbaikan emulator firmware ESC/POS (GS ( L / GS P), jalur Port langsung, antrean cetak tahan-kertas, dan modul Data Historis.

---

## Cara Pakai Singkat (3 Langkah)
1. Instal dan jalankan **RevData-Setup-6.0.0.exe**, lalu pasang password aplikasi pertama kali.
2. Dari menu **Beranda → Impor Backup iPos**, pilih file .i5bu toko Anda dan jalankan impor lokal (100% offline di PC Anda).
3. Gunakan **Mode Analisis Data** untuk memantau margin, cetak label rak, audit kasir/opname, serta **Mode Pencatatan** untuk pembukuan selisih nota, retur, setoran kasir, susut barang, biaya operasional & ekspor Excel 7-sheet di akhir bulan.

> **Privasi & Keamanan:** Seluruh proses baca .i5bu dan database SQLite berjalan **100% lokal di komputer Anda**. Pemutakhiran dari versi 5.x cukup instal langsung — data & catatan tersimpan aman.

---

**Balrev Dev** · Repository Source (Privat): github.com/AhmadFahriPratama/RevData