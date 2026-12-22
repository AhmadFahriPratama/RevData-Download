# RevData — Download (v6.7.0 — Studio Cetak Thermal Serbaguna, Agenda Tanggal & Fix Barcode Kemasan iPos)

Repositori publik ini khusus menyediakan **paket unduhan resmi aplikasi desktop RevData untuk Windows (.exe)**. Kode sumber pengembangan tersimpan terpisah pada repositori privat pengembang.

> **Dari Backup iPos menjadi Database Modern + Pembukuan Harian Toko — Studio Cetak Thermal serbaguna (kupon undian, voucher, nomor antrean, gambar & teks bebas), fitur Agenda Tanggal dengan pengingat kesiapan stok `H-2 minggu` / kustom + integrasi List Order otomatis, perbaikan akurasi barcode & harga kemasan `PAK` iPos, engine cetak Windows Native GDI Vektor, serta UI Obsidian yang ringkas.**

## Unduh Versi Terbaru (v6.7.0)

### Aplikasi Windows (direkomendasikan)
- **Installer Windows (.exe):** [RevData-Setup-6.7.0.exe](https://github.com/AhmadFahriPratama/RevData-Download/releases/download/v6.7.0/RevData-Setup-6.7.0.exe) (109.3 MB)
- **SHA-256:** `6f67b8b7257f59fbd1c4c117783bd35f080431a9d4688faf02dfae8bed103996`
- **Halaman Rilis GitHub:** https://github.com/AhmadFahriPratama/RevData-Download/releases/tag/v6.7.0

---

## Apa Baru di v6.7.0
- **Studio Cetak Thermal Serbaguna (Terpisah dari Tag Harga):**
  - Modul baru **Cetak Thermal** untuk mencetak berbagai kebutuhan toko di luar tag harga: *Kupon Undian Toko*, *Voucher Belanja*, *Nomor Antrean*, *Pengumuman Kasir*, *Slip Titip/Garansi*, maupun kanvas kustom bebas (`58 mm` & `80 mm`).
  - Mendukung blok **Gambar / Logo Toko** (konversi monokrom 1-bit *Atkinson dithering* & *threshold* tajam), **Teks** multi-gaya (skala, rata, tebal, blok *invert* hitam-putih, bingkai), **Kolom Isian Formulir Kupon**, **Baris 2 Kolom**, **Barcode 1D** (`Code 128B` / `EAN-13`), **Garis Potong (`✂`)**, serta nomor urut seri otomatis (`{NO}`, `{TANGGAL}`, `{JAM}`, `{TOKO}`) untuk cetak massal `1–500` lembar via **GDI 1-Bit**, **ESC/POS RAW**, maupun **PDF**.
- **Fitur Agenda Tanggal & Pengingat Kesiapan Stok (`H-2 Minggu` / Kustom):**
  - Modul baru **Agenda Tanggal** untuk menyiapkan daftar barang yang wajib tersedia pada hari-hari tertentu (mis. *Hari Batik Nasional*, *Tahun Ajaran Baru Sekolah*, *17 Agustus*, *Hari Guru*, *Lebaran*, atau momen toko lainnya).
  - Menarik stok langsung dari **Data Produk** bila barang sudah terdaftar, dan **otomatis memasukkan ke List Order (`Pemesanan`)** bila barang belum masuk katalog atau stok masih kurang dari target — lengkap dengan konversi 1-klik menjadi **Draf PO**.
  - Pengingat otomatis **H-14 (2 minggu)** yang dapat diatur bebas per agenda (`H-1` s.d. `H-180`), terhubung ke pusat notifikasi lonceng Topbar, toast pengingat sesi, dan kartu prioritas Beranda.
- **Perbaikan Akurasi Barcode & Harga Kemasan `PAK` iPos (`VERSI_SKEMA = 17`):**
  - Menghentikan pembuatan barcode `PK-{SKU}` palsu pada produk bersatuan tunggal (sehingga produk 1 satuan ber-barcode internal `EC-...` masuk ke 1 blok `A · Produk`, bukan 2 blok `B · ECER/PAK`).
  - Memperbaiki prioritas barcode kemasan agar EAN-13/ITF-14 asli kemasan `PAK` dari iPos tidak pernah tertimpa `PK-{SKU}`, memperbaiki pembacaan `hargaPakLevel` per urutan level harga, serta menyertakan *auto-heal* database lama tanpa perlu impor ulang.
- **Perapihan UI/UX Ringkas:** Menghapus teks tutorial, kotak contoh panjang, dan deskripsi bertele-tele di halaman *Tag Harga*, *Diagnostik*, *Pengaturan*, dan *Pencarian Cepat*.

## Ringkasan Fitur Utama

### 1. Pemisahan Penuh Dual-Database (`revdata.db` ↔ `pencatatan.db`)
- **Mode Analisis Data** (`revdata.db`, `VERSI_SKEMA = 17`) dan **Mode Pencatatan Operasional** (`pencatatan.db`) memakai **dua file SQLite terpisah**.
- Template *Cetak Thermal*, *Agenda Tanggal*, serta pembukuan toko tersimpan aman di `pencatatan.db` sehingga reset data, muat demo, maupun impor ulang `.i5bu` **tidak pernah menghapus data operasional toko**.

### 2. Pencetakan Tag Harga & Studio Thermal Presisi (GDI Vektor, GDI 1-Bit & ESC/POS)
- Mesin cetak desktop (**GDI Vektor Native ala iPos**, **GDI Gambar 1-Bit**, dan **ESC/POS RAW**), kalibrasi geser `X/Y`, barcode 1D `Code 128B` & `EAN-13`, deteksi *spooler* untuk **jeda otomatis saat kertas habis**, ditambah **Studio Cetak Thermal** serbaguna untuk kupon undian & kebutuhan cetak toko lainnya.

### 3. Pembukuan Operasional, Kesiapan Tanggal & Audit Toko Menyeluruh
- **Agenda Tanggal** dengan pengingat `H-2 minggu` (dapat diatur) yang langsung mengalirkan kekurangan barang ke **List Order & Draf PO**.
- Pembukuan selisih nota pembelian (*Auto-Match* faktur iPos), retur barang, setoran kasir, susut/rusak, kas & biaya operasional, audit kasir & *cycle-count* opname, mesin integritas `R1`–`R28`, serta 25 jenis laporan ekspor terpadu.

---

## Riwayat Rilis Sebelumnya
- **v6.6.0:** Engine cetak Windows Native GDI Vektor ala iPos, perbaikan `preload.cjs` ASAR, kalibrasi `X/Y`, Scan Cepat `/`, Tata Letak Kertas, & Starter Template Tag Harga.
- **v6.5.0:** Audit Mastery v16 (`tbl_perkiraan`, potong retur, konsinyasi), analitik lintas-data `F1–F5` (25 ekspor), integritas `R26–R28`, Code 128B, Undo/Redo, & jeda antrean otomatis saat kertas habis.
- **v6.4.0:** Editor template tag independen per jenis (EAN-13, Per Pak, Label Teks), analitik 360° kasir/ABC-XYZ/BOM/promo/pelanggan/cabang/konsinyasi, serta 8 laporan ekspor baru.
- **v6.3.0:** Tren margin dinamis lintas rentang, antrean tag terkategori, pemisahan opname beli vs fisik, desain ulang Audit, dan tema monokrom Obsidian.
- **v6.2.0:** Rombakan menyeluruh UI/UX Minimalis Obsidian Dark, grafik *spline*, dan penyederhanaan elemen lintas halaman.
- **v6.1.0:** Pemisahan Dual-DB (`revdata.db` ↔ `pencatatan.db`), perbaikan cetak termal GDI/ESC-POS, dan rombakan UI/UX.
- **v6.0.0:** Arsitektur 2 Mode (*Analisis Data* ↔ *Mode Pencatatan Modern*), Data Mastery iPos, pencarian cepat `Ctrl+K`, & ekspor Excel bulanan 7-sheet.

---

## Cara Pakai Singkat (3 Langkah)
1. Instal dan jalankan **RevData-Setup-6.7.0.exe**, lalu pasang kata sandi aplikasi pertama kali.
2. Dari menu **Beranda → Impor Backup iPos**, pilih file `.i5bu` toko Anda dan jalankan impor lokal (100% offline di PC Anda).
3. Gunakan **Mode Analisis Data** untuk memantau margin, cetak label rak GDI Vektor, **Studio Cetak Thermal** (kupon/voucher), **Agenda Tanggal** (pengingat stok hari penting), audit kasir/opname, serta **Mode Pencatatan** untuk pembukuan harian dan ekspor Excel akhir bulan.

> **Privasi & Keamanan:** Seluruh proses baca `.i5bu` dan kedua database SQLite berjalan **100% lokal di komputer Anda**. Pemutakhiran dari versi sebelumnya cukup instal langsung — seluruh data dan catatan pembukuan tersimpan aman.

---

**Balrev Dev** · Repository Source (Privat): github.com/AhmadFahriPratama/RevData
