# RevData — Download (v6.1.0 — Pemisahan Dual-DB, Perbaikan Cetak Termal & Rombakan UI/UX)

Repositori publik ini khusus menyediakan **paket unduhan resmi aplikasi desktop RevData untuk Windows (.exe)**. Kode sumber pengembangan tersimpan terpisah pada repositori privat pengembang.

> **Dari Backup iPos menjadi Database Modern + Pembukuan Harian Toko — analisis margin, audit kasir/opname, tag harga presisi, dan rekapan Excel akhir bulan dalam satu aplikasi.**

## Unduh Versi Terbaru (v6.1.0)

### Aplikasi Windows (direkomendasikan)
- **Installer Windows (.exe):** [RevData-Setup-6.1.0.exe](https://github.com/AhmadFahriPratama/RevData-Download/releases/download/v6.1.0/RevData-Setup-6.1.0.exe) (±114 MB)
- **Halaman Rilis GitHub:** https://github.com/AhmadFahriPratama/RevData-Download/releases/tag/v6.1.0

---

## Apa Baru di v6.1.0

### 1. Pemisahan Penuh Dual-Database (`revdata.db` ↔ `pencatatan.db`)
- **Mode Analisis Data** (`revdata.db`) dan **Mode Pencatatan Operasional** (`pencatatan.db`) kini memakai **dua file SQLite terpisah**.
- Reset data, muat data demo, migrasi skema (`VERSI_SKEMA = 14`), maupun impor ulang backup `.i5bu` sama sekali **tidak pernah menimpa atau menghapus data pembukuan toko**.
- Pengguna lama yang meng-upgrade dari `v6.0.0` otomatis dimigrasikan catatan lamanya secara aman ke `pencatatan.db`.

### 2. Perbaikan Total Pencetakan Tag Harga Termal (GDI & ESC/POS)
- Mengatasi masalah kertas keluar putih kosong pada printer termal GDI (seperti *iWare X58BT II*, *Xprinter*, dkk.):
  - Pencocokan otomatis `PaperSize` native driver dan jangkar horizontal mutlak `x = 0` untuk lebar kertas roll/fallback A4 agar label tidak lagi bergeser ke luar kepala cetak `48 mm`.
  - Binarisasi monokrom kontras tinggi + verifikasi piksel tinta non-nol + pemangkasan margin simetris `48 mm / 72 mm` dengan `NearestNeighbor` 1:1 dan paginasi roll maks `220 mm`.
  - Perbaikan densitas bit-image `ESC * m=1` (203 DPI), aktif otomatis mode cetak langsung desktop, serta kontrol `Ukuran Kertas GDI` langsung di Panel Cetak.

### 3. Identitas Merek Baru (*Tag & Analitik Prisma*) & Rombakan UI/UX Menyeluruh
- Pembaruan ikon aplikasi, favicon, splash screen Electron, serta bitmap installer NSIS dengan mark modern *Tag & Analitik Prisma*.
- Rombakan desain *Slate & Cobalt Editorial*, perbaikan proporsi arc `DonutStatus` dan polaritas warna `MiniBars`, overlay `HPP` + garis rata-rata di *Data Historis*, susunan baru *Beranda*, 3 tab pada *Slide-Over Produk*, serta formulir buku harian kolapsibel di *Mode Pencatatan*.

---

## Riwayat Rilis Sebelumnya
- **v6.0.0:** Arsitektur 2 Mode (*Analisis Data ↔ Mode Pencatatan Modern*), Data Mastery iPos (BOM Rakitan, Mutasi Cabang, Laci Kasir Shift, R22–R25), pencarian cepat `Ctrl+K`, & ekspor Excel bulanan 7-sheet.
- **v5.4.0:** Dukungan Native GDI PaperSize untuk printer termal iWare/POS-58, pelanggan & piutang aging, promo otomatis Tag Harga, FEFO kedaluwarsa, stok multi-cabang, dan urutan lokasi rak.
- **v5.3.1:** Perbaikan emulator firmware ESC/POS (`GS ( L` / `GS P`), jalur Port langsung, antrean cetak tahan-kertas, dan modul Data Historis.

---

## Cara Pakai Singkat (3 Langkah)
1. Instal dan jalankan **RevData-Setup-6.1.0.exe**, lalu pasang password aplikasi pertama kali.
2. Dari menu **Beranda → Impor Backup iPos**, pilih file `.i5bu` toko Anda dan jalankan impor lokal (100% offline di PC Anda).
3. Gunakan **Mode Analisis Data** untuk memantau margin, cetak label rak, audit kasir/opname, serta **Mode Pencatatan** untuk pembukuan selisih nota, retur, setoran kasir, susut barang, biaya operasional & ekspor Excel 7-sheet di akhir bulan.

> **Privasi & Keamanan:** Seluruh proses baca `.i5bu` dan kedua database SQLite berjalan **100% lokal di komputer Anda**. Pemutakhiran dari versi sebelumnya cukup instal langsung — seluruh data dan catatan pembukuan tersimpan aman.

---

**Balrev Dev** · Repository Source (Privat): github.com/AhmadFahriPratama/RevData