# RevData — Download (v2.5.0 — Perbaikan Final Startup)

Repositori ini berisi **paket unduhan RevData v2.5.0 — Perbaikan Final Startup** — **aplikasi Windows utuh (.exe)** yang mengubah ekspor Excel dari POS populer Indonesia (iPos, Ketoko, Moka, Olsera, Qasir, Majoo, Pawoon, Kasir Pintar) menjadi **database harga modern** berbasis SQLite/Prisma, lengkap dengan mesin profit tiga lapis, snapshot impor, dan mesin cetak tag harga.

> **Dari Ekspor Excel POS menjadi Database Modern — setiap harga terpantau marginnya, setiap label rak selalu akurat.**

## Unduh

### Aplikasi Windows (direkomendasikan)
- **Installer .exe (langsung):** [RevData-Setup-2.5.0.exe](https://github.com/AhmadFahriPratama/RevData-Download/releases/download/v2.5.0/RevData-Setup-2.5.0.exe) (~127 MB)
- **GitHub Release:** https://github.com/AhmadFahriPratama/RevData-Download/releases/latest

### Source Code
- **File ZIP (langsung):** [RevData-v2.5.0-source.zip](https://github.com/AhmadFahriPratama/RevData-Download/releases/download/v2.5.0/RevData-v2.5.0-source.zip)

## Cara Install Aplikasi Windows

1. Unduh **RevData-Setup-2.5.0.exe**
2. Jalankan — ikuti wizard berbahasa Indonesia: **sambutan bermerek → perjanjian lisensi → pilih folder → pemasangan**
3. Pada halaman penyelesaian, centang **"Jalankan RevData sekarang"**
4. Pemakaian pertama: wizard **onboarding 4 langkah** — identitas toko → **mode penjualan & level harga** → impor Excel (**barang pak terdeteksi otomatis**) → margin per jenis & rentang

> Catatan: bila Windows SmartScreen muncul peringatan, klik **More info → Run anyway** (installer belum ditandatangani digital). Data tersimpan lokal di `%APPDATA%\RevData` — uninstall tidak menghapus data Anda.

## Catatan v2.5.0 — Perbaikan Final: Aplikasi Selalu Terbuka

Masalah **"stuck di Menyambung antarmuka…"** saat membuka aplikasi telah ditemukan dan diperbaiki tuntas:

- **Akar masalah** — pengguna yang memperbarui aplikasi membawa database buatan versi lama; server menunggu endpoint yang membaca tabel baru yang belum ada di database lama → respons 500 terus-menerus → splash menggantung 90 detik lalu gagal.
- **Jendela utama selalu terbuka** — kesehatan server kini diukur lewat `/api/kesehatan` yang tidak menyentuh database, sehingga splash tidak pernah menggantung karena kondisi database.
- **Database lama di-upgrade otomatis** — saat aplikasi dibuka, skema database diperiksa; bila dibuat versi lama: **salinan cadangan berstempel** dibuat dulu (maks 5 disimpan), lalu tabel & kolom baru ditambahkan (`CREATE TABLE IF NOT EXISTS` + `ALTER ADD COLUMN` + isian nilai waktu untuk baris lama + indeks) — **data produk/harga tetap utuh 100%**.
- **Layar pemulihan di dalam aplikasi** — bila database tetap bermasalah (mis. terkunci antivirus), tampil layar berbahasa Indonesia dengan tombol **"Perbaiki & Coba Lagi"** yang menjalankan cek server → cek skema → perbaiki → verifikasi.
- Timeout tunggu server dipangkas 90 s → 45 s dengan pesan galat yang menampilkan cuplikan penyebab.

## Catatan v2.4.1 — Warisan Karamel & Startup Anti-Gagal

- **Palet baru "Warisan Karamel"** — seluruh antarmuka kini **oren · cokelat · putih**: aksen karamel oren `#C2410C`, teks cokelat kopi, kartu putih gading; mode malam memakai cokelat gelap dengan oren menyala `#EA580C`. Termasuk grafik, chip kategori tag, splash, ikon aplikasi (.ico), dan branding wizard pemasangan.
- **Perbaikan kritis: aplikasi kini pasti bisa dibuka** — akar masalah ditemukan: symlink `@prisma/client-<hash>` hasil pelacakan berkas Next.js menjadi mati di Windows sehingga server lokal gagal boot saat aplikasi dijalankan. Kini symlink disalin sebagai berkas sungguhan (dereference) + pemeriksaan ganda otomatis saat build.
- **Diagnostik startup penuh** — log bergulir tersimpan di `%APPDATA%\RevData\logs\revdata.log`; bila terjadi galat, dialog galat menawarkan tombol **Buka folder log** dan menampilkan cuplikan penyebab.
- **Satu instance terkunci** — membuka RevData dua kali tidak lagi berisiko konflik kunci database SQLite.
- **Installer makin tangguh** — otomatis mematikan RevData yang sedang berjalan sebelum memasang, **verifikasi berkas inti pasca-salin** (exe / server / database / mesin Prisma Windows) dengan pesan jelas bila antivirus memblokir.
- Versi sebelumnya: lihat riwayat [releases](https://github.com/AhmadFahriPratama/RevData-Download/releases).

## Catatan v2.4.0 — Sistem Harga Lengkap & Barang Pak

- **4 Mode Penjualan** — setiap bakul punya cara penetapan harga sendiri; pilih di wizard langkah 2 atau Pengaturan:
  - **Satu Harga** — semua pembeli satu harga (label tunggal).
  - **Level Harga** — harga per jenis pembeli: Umum → Grosir → Bakul, dengan **Tangga Level Harga** yang memperlihatkan bakul berada di level harga berapa lengkap syarat minimal pembelian & margin minimum.
  - **Rentang Harga** — harga nego min–maks per produk; label menampilkan rentang (contoh: Rp 58.000 – 62.000).
  - **Berdasar Jumlah** — tangga harga otomatis per jumlah beli (1–5 harga X, 6–11 harga Y, ≥12 harga Z) dari kolom Min. Qty Grosir + Harga Grosir.
- **Margin per Jenis Produk** — jenisnya berbeda, profitnya berbeda: rokok tipis (2,5%), sembako 7%, snack 12%, sanitary 14%, dst (bawaan dari riset pasar grosir Indonesia, bisa diubah). Prioritas margin minimum kini tiga lapis: **level harga → margin jenis → rentang global**.
- **Deteksi otomatis barang pak saat setup** — RevData langsung mengenali barang kemasan saat file Excel diunggah:
  - **Barcode kedua** (EAN ke-2): kolom "Barcode 2", "Barcode Pak/Karton/Dus", "ITF-14", dll dipetakan otomatis.
  - **Barcode karton ITF-14 (14 digit)** disimpan utuh — pemindai karton dikenali langsung; karton turunan dari barcode unit (pola GS1 umum) tetap dikenali via dasar EAN-13.
  - **Isi per pak** dari kolom "Isi Dus/Karton/Pack" **dan dari nama barang** ("ISI 24", "@24", "1X24", "RENTENG ISI 10").
- **Pindai barcode karton** — pencarian kini menerima 13 & 14 digit: pindai kemasan → barang muncul beserta isi per pak dan estimasi harga satu kemasan.
- **Tag harga makin kaya** — blok baru di mesin adaptif (layar SVG & PDF identik): baris **info pak** ("1 DUS = 24 Pcs") dan **tangga harga per jumlah** ("≥6 Rp 30.000 · ≥12 Rp 29.000"); harga rentang nego tampil di blok harga; **label bakul otomatis memakai barcode pak** bila ada. Elemen baru bisa diatur di editor kustom (aktif/skala/posisi), degradasi tetap berurutan.
- **Dashboard** — chip mode penjualan + jumlah barang pak; strip **Kesehatan Margin per Jenis** (hijau sehat, merah berapa produk di bawah aturan); grafik tetap safir monokrom.
- **Harga & Profit** — tab baru **Margin per Jenis**: jumlah produk, margin rata-rata vs margin minimum jenis & bakul, kepatuhan per kategori.
- **Detail Produk** — seksi **Barang Pak & Model Harga**: atur barcode pak (validasi EAN-13/ITF-14), isi & satuan kemasan, rentang nego, tangga jumlah (maks 6 tangga, validasi harga grosir logis).
- **Pengaturan** — seksi baru **Mode Penjualan** (ganti mode kapan pun, tanpa hilangkan data) & **Margin per Jenis** (CRUD + tombol Isi Bawaan).
- **Impor** — statistik **Barang Pak terdeteksi** kini tampil di ringkasan sukses wizard.

## Fitur Ringkas

- **Aplikasi Windows utuh** — installer `.exe` NSIS berbahasa Indonesia (sambutan, lisensi, pilih folder, shortcut desktop + Start Menu, uninstaller, entri Add/Remove Programs), database SQLite otomatis, satu instance, port lokal acak.
- **Mode Penjualan** — satu harga / level / rentang / jumlah, menyatu ke seluruh modul (harga, produk, label).
- **Mode Malam** — toggle bulan/matahari di topbar; seluruh modul, kartu kaca, grafik SVG, tabel, dan pil status ikut beradaptasi. Default mengikuti tema sistem Windows.
- **Splash loading "made by Fahri Pratama"** — medali cincin VSync berputar + animasi logo, **persentase memuat real-time 0–100%**, hint "klik untuk lewati", sadar tema.
- **Palet "Warisan Karamel"** — dashboard berkelas tanpa warna-warni: tangga karamel monokrom untuk grafik perbandingan, warna semantik hanya untuk status (hijau lolos, merah di bawah margin).
- **Mode Pribadi (tutup saldo)** — satu klik ikon mata menyembunyikan seluruh nilai uang/saldo menjadi `Rp ••••••` agar tidak terbaca khalayak umum; bertahan antar sesi.
- **Grafik dimaksimalkan** — margin mingguan 3 seri interaktif dengan grid, garis rata-rata, inspektur hover; donat komposisi nilai stok; bar top produk; ring kepatuhan aturan margin.
- **Pengorderan ditingkatkan** — tab Draf/Riwayat berhitung, pencarian, medali pemasok, kesehatan stok berwarna.
- **Onboarding 4 langkah** — identitas toko → **mode penjualan** & level harga → impor Excel (deteksi barang pak) → margin per jenis & rentang; muncul otomatis saat database kosong.
- **Snapshot impor + diff**, **mesin profit tiga lapis**, **level harga fleksibel maks. 5**, **antrean cetak otomatis**.
- **Mesin tag harga v2.1** — 8 template bawaan + preset kustom, roll 58 mm & A4, ekspor PDF vektor font ter-embed, strip uji cetak 1:1.
- **Asisten pengadaan** — draf pesanan otomatis dari reorder point, alur kirim/terima, ekspor WhatsApp/XLSX/PDF berkop.
- **Laporan xlsx / md / txt** — perubahan harga, margin, stok, log harga.

## Tech Stack

Aplikasi: **Electron 37** + Next.js 16 (App Router, standalone) · TypeScript 5 · Tailwind CSS 4 + shadcn/ui · Prisma + SQLite · TanStack Query · Zustand · framer-motion · pdf-lib + fontkit · SheetJS · Plus Jakarta Sans.

## Menjalankan dari Source Code

```bash
# 1. Ekstrak zip, masuk folder project, lalu instal dependensi
bun install

# 2. Buat file .env
echo 'DATABASE_URL="file:./db/custom.db"' > .env

# 3. Push skema Prisma ke SQLite
bun run db:push

# 4. (Opsional) Data demo "Toko Bahagia" — 1.246 SKU aktif, 300+ barang pak
bun scripts/seed.ts

# 5. Jalankan dev server
bun run dev
# buka http://localhost:3000
```

## Membangun Ulang Installer Windows

```bash
# Build penuh (semua tahap)
bash scripts/build-windows.sh

# Atau per tahap (memudahkan diagnosis):
bash scripts/build-windows.sh prepare   # prisma + next build standalone
bash scripts/build-windows.sh assets    # db kosong + ikon + bitmap installer
bash scripts/build-windows.sh pack      # electron-builder → win-unpacked
bash scripts/build-windows.sh nsis      # installer NSIS branded

# output: desktop/dist/RevData-Setup-2.4.1.exe
```

---

*made by Fahri Pratama*
