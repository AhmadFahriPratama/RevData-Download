# RevData — Download (v5.3.1 — Akar Masalah Cetak Kosong Ditemukan & Diperbaiki)

Repositori ini berisi **paket unduhan RevData v5.3.1** — **aplikasi Windows utuh (.exe)** yang mengimpor **file backup resmi iPos (.i5bu)** menjadi **database harga modern** berbasis SQLite/Prisma. v5.3.1 menutup akar masalah cetak tag kosong berkat **emulator firmware ESC/POS** (bukti piksel per format): **fix fatal urutan byte GS ( L** (format Grafik kini benar-benar mencetak), **GS P** untuk band bit-image lintas-satuan firmware, dan **jalur kirim Port** yang menulis byte langsung ke USB/COM tanpa driver — jawaban untuk driver raster-GDI yang menelan RAW.

> **Dari Backup iPos menjadi Database Modern — dibuka satu password, semua harga terpantau marginnya, setiap label rak selalu akurat.**

## Unduh

### Aplikasi Windows (direkomendasikan)
- **Installer .exe (langsung):** [RevData-Setup-5.3.1.exe](https://github.com/AhmadFahriPratama/RevData-Download/releases/download/v5.3.1/RevData-Setup-5.3.1.exe) (±110 MB)
- **GitHub Release:** https://github.com/AhmadFahriPratama/RevData-Download/releases/tag/v5.3.1

### Source code
- [RevData-source-v5.3.1.zip](https://github.com/AhmadFahriPratama/RevData-Download/releases/download/v5.3.1/RevData-source-v5.3.1.zip) (±3,7 MB)

## Apa Baru di v5.3.1 — Akar Masalah Cetak Kosong Ditemukan

Investigasi kali ini memakai **emulator firmware ESC/POS** — interpreter spesifikasi Epson yang merender byte RevData menjadi piksel persis seperti printer, di 4 profil firmware — membandingkan dengan mekanisme struk iPos bawaan yang terbukti mencetak.

### 1. FIX FATAL — Format Grafik (GS ( L) selalu kertas kosong
- Perintah print dikirim dengan fn (50) **sebelum** m (48) — spesifikasi Epson mewajibkan m dulu; m≠48 → **perintah dilewati firmware** → grafik tersimpan tak pernah dicetak. Kini urutan benar; emulator membuktikan tinta 0.00 % → 12.55 %.

### 2. FIX — Bit-image (ESC *) lintas satuan firmware
- Spasi band kini dikunci 1 dot kepala via **GS P 203 203** — maju tepat 8 dot per band pada firmware satuan-Epson maupun satuan-dot (tinggi render identik di kedua profil).

### 3. BARU — Jalur kirim Port (bypass driver raster-GDI)
- Kertas kosong di SEMUA format + TEST 1 teks murni = driver raster-GDI menelan RAW. Kini ada toggle **Driver / Port** di panel Diagnostik: jalur **Port** menulis byte langsung ke USB/COM printer (kernel32 CreateFile) tanpa driver — jalur yang sama dengan self-test. Pilihan tersimpan, dipakai cetak nyata; jurnal mencatat DriverName + PortName printer.

### 4. Perbaikan v5.3.0 (masih berlaku)
- Antrean cetak massal tahan-kertas (batch kecil, penjaga spooler EnumJobs, penjaga rol, jeda/lanjut/hentikan, sejarah cetak jujur) + modul **Data Historis** (agregasi latar belakang: KPI 30 hari, grafik omzet/qty, terlaris + velocity, produk mati, timeline per produk).

## Apa Baru di v5.3.0 — Antrean Cetak Tahan Kertas + Data Historis

### 1. Antrean Cetak Massal — penjaga kertas (baru)
- **Mesin antrean bertahap** — total tag dibelah batch kecil (bawaan 20 tag): PDF kecil per batch, memori terbatas, progres nyata, tahan-putus di tengah jalan.
- **Penjaga spooler** — antrean printer Windows dipantau langsung: job RevData ber-flag kertas habis/jam/offline/pintu terbuka → **jeda otomatis** sampai printer siap, lanjut sendiri setelahnya.
- **Penjaga rol** — estimasi label per rol (bawaan 700) + hitungan per printer: antrean berhenti **sebelum kertas putus**, lanjut setelah konfirmasi ganti rol.
- **Kendali penuh di dialog cetak massal**: progres, kecepatan, ETA, byte terkirim vs tertulis, tombol **Jeda / Lanjutkan / Hentikan** + kartu peringatan kertas 3 aksi.
- **Sejarah cetak jujur** — hanya tag yang benar-benar terkirim yang tercatat (bukti per produk).
- **Pengaturan massal** (tag per batch, jeda antar batch, label per rol, ambang, cek spooler) tersimpan antar sesi.

### 2. Data Historis — pelacak latar belakang (modul baru, grup Riwayat)
- **Agregasi SQL penuh di latar belakang** — penjualan harian (qty/HPP/nota dari kartu stok KSR + omzet **aktual** dari detail nota kasir) dan pembelian harian dari riwayat beli; berjalan **otomatis pasca impor sukses** tanpa menahan impor.
- **Progres nyata tersimpan database** (pengganti animasi palsu) — kartu sinkronisasi berprogres.
- **KPI 30 hari, grafik omzet & qty harian, produk terlaris** dengan velocity + sisa hari stok (cover), **produk mati**, dan **timeline per produk**.
- Database lama **di-upgrade otomatis** (skema v10: PenjualanHarian, PembelianHarian, TugasLatar).

### 3. Perapian UI
- Semua tampilan versi, jargon teknis, dan kalimat penjelas dihapus — UI kini hanya menampilkan label, data & status fungsional.

## Apa Baru di v5.2.0 — Empat Format Termal + Mode Teks

### 1. Mode Teks — Jalur PASTI MENCETAK (gaya struk iPos)
- Jika semua format gambar tidak dikenal firmware, **Mode Teks** adalah jalan terakhir yang selalu berhasil: tag disusun dari perintah teks native ESC/POS — **kategori, harga besar (ukuran ganda + tebal), nama produk, dan barcode DIRENDER FIRMWARE** via `GS k` (EAN-13/EAN-8) — persis mekanisme cetak struk yang membuat iPos bekerja sempurna di printer yang sama.
- Tanpa raster, tanpa PDF, tanpa gambar: **tidak ada firmware termal yang tidak bisa mencetak teks**.
- Pilih **"Mode Teks — struk (paling pasti)"** di panel Cetak bila kertas masih kosong dengan format lain.

### 2. Empat Format Termal di Panel Cetak
- **Bit-image klasik (ESC *)** — *bawaan baru*: format Epson orisinal yang didukung hampir semua firmware termal murah.
- **Grafik Xprinter (GS ( L)** — raster "graphics area" yang dipakai SDK resmi keluarga Xprinter/HPRT (keluarga OEM tempat iWare menempel).
- **Raster modern (GS v 0)** — tersedia untuk printer yang mendukung.
- **Mode Teks** — dijamin tercetak (lihat atas).
- Format **tersimpan otomatis**; tekan **Uji Termal dengan Format Aktif** untuk mencari format yang cocok dalam beberapa klik — hasil tercetak = format yang tepat.

### 3. Perbaikan Spesifikasi Fatal: ESC L → GS L
- Temuan audit: perintah margin kiri lama mengirim `ESC L` — **di spesifikasi ESC/POS `ESC L` adalah "masuk mode halaman"** yang membuat semua data menumpuk di buffer tanpa pernah dicetak (gejala kertas kosong persis). Margin kini dikirim dengan `GS L` yang benar.

### 4. Bawaan Format Lama Tidak Diam-Diam Terpakai
- Pengguna v5.1.0 yang tersimpan dengan format lama (raster — terbukti diabaikan firmware iWare) **otomatis dimigrasikan ke Bit-image** saat pertama kali membuka aplikasi.

---

## Apa Baru di v5.1.0 — Audit Cetak Tahap Satu

- **Dua format termal** (Raster GS v 0 / Bit-image ESC *) + tombol **Uji Termal** (strip uji 58 mm via jalur RAW, diagnosis 2 klik) + **kualitas cetak supersample 2×** (huruf utuh, garis tipis tidak hilang, celah barcode tetap putih) + guard strip kosong (< 0,3 % tinta ditolak dengan pesan jelas).

## Apa Baru di v5.0.1 — Cetak Pasti Keluar & Data Jujur

- **Cetak tag harga via ESC/POS RAW** (byte mentah datatype RAW ke spooler Windows — jalur yang tidak dibisukan driver murah) + fallback PDF otomatis.
- **Barcode korup iPos direparasi otomatis** (suffix `NaN`/`undefined` dibuang saat impor; audit I-3 menerima barcode internal ECER 9–14 digit).
- **Umur data ditampilkan jujur** ("Data iPos per <tanggal>" + pengingat impor ulang).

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
- **Tag Harga** — 4 kategori barcode (EAN-13 / ECER-PAK / Gabungan / Tanpa Barcode), pratinjau 1:1, sejarah cetak, **empat format termal + uji printer langsung + mode teks pasti-mencetak**.
- **Audit Data** — 20 cek dalam 5 keluarga + ekspor CSV.
- **Integritas** — 14 aturan anti-kecurangan, skor berlabel Aman→Kritis, dialog bukti.
- **Laporan & Pemesanan** — ekspor, analitik, draf pesanan stok.
- **Tema Tinta-Kertas** — monokrom hitam-putih, Mode Terang & Gelap, loading kerangka.

## Cara Pakai (3 langkah)
1. Buka iPos → menu **Backup** → buat backup (file `.i5bu`).
2. Buka RevData → **Beranda → Impor Backup iPos** → pilih file → Analisa → Impor.
3. Semua modul terisi otomatis: Produk, Harga, Riwayat Beli, Aktivitas, Pemasok, Label, Audit, Laporan.

## Panduan Cetak Tag Harga (printer iWare / POS-58 murah)
1. Panel Cetak → pilih **Printer Tujuan** (printer termal Anda) → aktifkan **Cetak senyap**.
2. Tekan **Uji Termal dengan Format Aktif** — kertas tercetak jelas = format cocok.
3. Kertas kosong? Ganti **Format termal** (urutan coba: Bit-image → Grafik Xprinter → Raster) lalu uji lagi.
4. Semua format gambar gagal? Pilih **Mode Teks — struk (paling pasti)** — dijamin tercetak di semua printer termal, gaya struk iPos (harga besar + barcode dirender printer).

> Privasi: file backup dibaca sepenuhnya di komputer Anda. Tidak ada data yang dikirim ke internet. Password user di backup **dibuang saat parsing** dan tidak pernah tersimpan.

> Pemutakhiran dari v5.0.x / v4.x: cukup instal di atasnya — **data tetap utuh**. Pengaturan cetak lama ikut dimigrasikan otomatis.

---

**Balrev Dev** · Repo privat: github.com/AhmadFahriPratama/RevData
