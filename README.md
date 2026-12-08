# RevData — Download (v5.1.0 — Audit Cetak Total: Kertas Kosong Tuntas)

Repositori ini berisi **paket unduhan RevData v5.1.0** — **aplikasi Windows utuh (.exe)** yang mengimpor **file backup resmi iPos (.i5bu)** menjadi **database harga modern** berbasis SQLite/Prisma. v5.1.0 adalah **hasil audit menyeluruh jalur cetak tag harga**: printer iWare/POS-58 murah yang tetap mencetak **kertas kosong** kini punya dua format perintah, tombol diagnosa 2 klik, dan kualitas cetak yang lebih tajam.

> **Dari Backup iPos menjadi Database Modern — dibuka satu password, semua harga terpantau marginnya, setiap label rak selalu akurat.**

## Unduh

### Aplikasi Windows (direkomendasikan)
- **Installer .exe (langsung):** [RevData-Setup-5.1.0.exe](https://github.com/AhmadFahriPratama/RevData-Download/releases/download/v5.1.0/RevData-Setup-5.1.0.exe) (±110 MB)
- **GitHub Release:** https://github.com/AhmadFahriPratama/RevData-Download/releases/tag/v5.1.0

### Source code
- [RevData-source-v5.1.0.zip](https://github.com/AhmadFahriPratama/RevData-Download/releases/download/v5.1.0/RevData-source-v5.1.0.zip) (±3,2 MB)

## Apa Baru di v5.1.0 — Audit Cetak Total

### 1. Dua Format Perintah Termal — Kertas Kosong Tuntas
- **Hasil audit:** paket cetak lama (raster `GS v 0`) strukturnya benar — tetapi **firmware printer termal murah (keluarga Xprinter/iWare) banyak yang tidak mengenalnya**: byte raster dilahap sebagai perintah tak dikenal, hanya feed akhir dieksekusi → kertas kosong keluar tanpa isi.
- **Solusi:** panel Cetak kini punya **Format termal**:
  - **Raster modern (GS v 0)** — bawaan, untuk printer yang mendukung raster.
  - **Bit-image klasik (ESC *)** — format Epson orisinal yang didukung **hampir semua printer termal murah**, termasuk firmware tanpa raster.
- Kertas kosong? Pilih **Bit-image klasik** lalu cetak lagi — pilihan tersimpan otomatis.

### 2. Tombol "Uji Termal ke Printer" — Diagnosis 2 Klik
- Mengirim **strip uji 58 mm lewat jalur RAW sungguhan** dengan format aktif — tanpa perlu kertas tag.
- Hasil cetak jelas = format cocok; kertas kosong = ganti format lalu uji lagi. Pesan uji membawa **jumlah byte terkirim** agar masalah mudah dilaporkan.

### 3. Kualitas Cetak Naik — Supersample 2×
- Tag di-render **2× resolusi kepala cetak** lalu diturunkan dengan rata-rata area (standar driver printer): **huruf lebih utuh, garis tipis tidak hilang, celah barcode tetap putih** — barcode lebih mudah discan.
- Tag yang lebih sempit dari kepala cetak kini **terpusat otomatis** di kertas.

### 4. Tidak Ada Lagi Strip Kosong Tanpa Penjelasan
- Halaman yang ter-raster **nyaris tanpa tinta (< 0,3 %)** ditolak dengan pesan galat yang jelas — aplikasi tidak akan diam-diam mencetak kertas kosong.

---

## Apa Baru di v5.0.1 — Cetak Pasti Keluar & Data Jujur

### 1. Cetak Tag Harga — Jalur ESC/POS RAW
- Printer termal murah yang *membisukan* job cetak kini menerima **byte ESC/POS mentah langsung** ke spooler Windows (datatype RAW, standar industri POS).
- Bila driver menolak RAW, otomatis jatuh ke jalur PDF — selalu ada jalur yang bekerja.

### 2. Barcode Korup iPos Direparasi Otomatis
- Barcode sisa perhitungan gagal iPos seperti `20593745931NaN` **dipulihkan otomatis** saat impor (suffix `NaN`/`undefined` dibuang); audit **I-3** menerima barcode internal ECER iPos (numerik 9–14 digit).

### 3. Umur Data Ditampilkan Jujur
- Klaim "Database terkini" diganti strip **"Data iPos per <tanggal>**" di Beranda & Harga + pengingat impor ulang bila backup lebih baru tersedia.

---

## Apa Baru di v5.0.0 — Password Aplikasi

- **Satu password aplikasi** menggantikan sistem akun pengguna & Mode Kasir Darurat — tanpa username, tanpa peran.
- Password hanya tersimpan sebagai **hash scrypt**; salah 5 kali terkunci 5 menit.
- **Pengaturan › Password Aplikasi** untuk ganti sandi; lupa password ada jalur pemulihan (`reset-password.flag`).
- Perbaikan **"Server merespons dengan status 401"** pada aplikasi terpasang (kunci sesi stabil per-installasi).

---

## Fitur Inti (tetap)
- **Impor backup iPos .i5bu** — parser TypeScript murni: 104 tabel dibaca < 1 detik, **100% lokal** (tidak ada data keluar).
- **Produk** — katalog, stok, barcode (EAN-13, ECER-PK), barang pak/kemasan.
- **Harga & Profit** — level harga 2–6 (nama diatur lewat Pengaturan), harga pak eksplisit per level, harga jumlah dengan margin per tier.
- **Riwayat Beli + Pemasok** — timeline harga pokok, kartu stok FIFO, HPP aktual.
- **Aktivitas** — log iPos: timeline, kasir (nota dipulihkan termasuk yang dihapus), opname, pengguna + matriks hak akses.
- **Tag Harga** — 4 kategori barcode (EAN-13 / ECER-PAK / Gabungan / Tanpa Barcode), pratinjau 1:1, sejarah cetak, **dua format termal + uji printer langsung**.
- **Audit Data** — 20 cek dalam 5 keluarga + ekspor CSV.
- **Integritas** — 14 aturan anti-kecurangan, skor berlabel Aman→Kritis, dialog bukti.
- **Laporan & Pemesanan** — ekspor, analitik, draf pesanan stok.
- **Tema Tinta-Kertas** — monokrom hitam-putih, Mode Terang & Gelap, loading kerangka.

## Cara Pakai (3 langkah)
1. Buka iPos → menu **Backup** → buat backup (file `.i5bu`).
2. Buka RevData → **Beranda → Impor Backup iPos** → pilih file → Analisa → Impor.
3. Semua modul terisi otomatis: Produk, Harga, Riwayat Beli, Aktivitas, Pemasok, Label, Audit, Laporan.

> Privasi: file backup dibaca sepenuhnya di komputer Anda. Tidak ada data yang dikirim ke internet. Password user di backup **dibuang saat parsing** dan tidak pernah tersimpan.

> Pemutakhiran dari v5.0.0 / v4.x: cukup instal di atasnya — **data tetap utuh**. Pengaturan cetak lama tetap berlaku.

---

**Balrev Dev** · Repo privat: github.com/AhmadFahriPratama/RevData
