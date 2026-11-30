# RevData — Download (v2.3.1 Windows Edition)

Repositori ini berisi **paket unduhan RevData v2.3.1 — Windows Edition** — **aplikasi Windows utuh (.exe)** yang mengubah ekspor Excel dari POS populer Indonesia (iPos, Ketoko, Moka, Olsera, Qasir, Majoo, Pawoon, Kasir Pintar) menjadi **database harga modern** berbasis SQLite/Prisma, lengkap dengan mesin profit, snapshot impor, dan mesin cetak tag harga.

> **Dari Ekspor Excel POS menjadi Database Modern — setiap harga terpantau marginnya, setiap label rak selalu akurat.**

## Unduh

### Aplikasi Windows (direkomendasikan)
- **Installer .exe (langsung):** [RevData-Setup-2.3.1.exe](https://github.com/AhmadFahriPratama/RevData-Download/releases/download/v2.3.1/RevData-Setup-2.3.1.exe) (~127 MB)
- **GitHub Release:** https://github.com/AhmadFahriPratama/RevData-Download/releases/latest

### Source Code
- **File ZIP (langsung):** [RevData-v2.3.1-source.zip](https://github.com/AhmadFahriPratama/RevData-Download/releases/download/v2.3.1/RevData-v2.3.1-source.zip)

## Cara Install Aplikasi Windows

1. Unduh **RevData-Setup-2.3.1.exe**
2. Jalankan — ikuti wizard berbahasa Indonesia: **sambutan bermerek → perjanjian lisensi → pilih folder → pemasangan**
3. Pada halaman penyelesaian, centang **"Jalankan RevData sekarang"**
4. Pemakaian pertama: wizard **onboarding 4 langkah** — identitas toko → sumber data → impor Excel → atur margin

> Catatan: bila Windows SmartScreen muncul peringatan, klik **More info → Run anyway** (installer belum ditandatangani digital). Data tersimpan lokal di `%APPDATA%\RevData` — uninstall tidak menghapus data Anda.

## Catatan v2.3.1 — Perbaikan Installer & Startup

- **Perbaikan kritis:** aplikasi sekarang dapat dijalankan dengan benar (bug pada proses utama Electron sebelumnya membuat jendela tidak pernah tampil).
- **Sesi pemasangan profesional:** bilah sisi bermerek RevData, halaman **perjanjian lisensi** berbahasa Indonesia (kotak persetujuan wajib), teks sambutan kustom, halaman penyelesaian dengan opsi jalankan aplikasi.
- **Splash startup bermerek:** animasi logo + cincin VSync + status progres ("Menyiapkan basis data → Memulai server lokal → Menyambung antarmuka") dengan transisi memudar mulus ke jendela utama.
- **Startup lebih tangguh:** identitas taskbar Windows benar (`AppUserModelId`), anti layar kosong pada GPU lawas (hardware acceleration dimatikan dengan aman), coba ulang otomatis bila antarmuka gagal dimuat, dialog galat yang jelas alih-alih crash senyap.
- **Installer lebih ramping:** mesin Prisma non-Windows dibuang dari paket (133 → 127 MB) tanpa mengorbankan fungsi apa pun.
- **Uninstaller lebih baik:** menawarkan penghapusan data usaha (`%APPDATA%\RevData`) — pilihan di tangan Anda.

## Fitur Ringkas

- **Aplikasi Windows utuh** — installer `.exe` NSIS berbahasa Indonesia (sambutan, lisensi, pilih folder, shortcut desktop + Start Menu, uninstaller, entri Add/Remove Programs), database SQLite otomatis, satu instance, port lokal acak.
- **Mode Malam** — toggle bulan/matahari di topbar; seluruh modul, kartu kaca, grafik SVG, tabel, dan pil status ikut beradaptasi. Default mengikuti tema sistem Windows.
- **Splash loading "made by Fahri Pratama"** — medali cincin VSync berputar + animasi logo, **persentase memuat real-time 0–100%**, hint "klik untuk lewati", sadar tema.
- **Palet "Safir Tenang"** — dashboard berkelas tanpa warna-warni: tangga biru monokrom untuk grafik perbandingan, warna semantik hanya untuk status (hijau lolos, merah di bawah margin).
- **Mode Pribadi (tutup saldo)** — satu klik ikon mata menyembunyikan seluruh nilai uang/saldo menjadi `Rp ••••••` agar tidak terbaca khalayak umum; bertahan antar sesi.
- **Grafik dimaksimalkan** — margin mingguan 3 seri interaktif dengan grid, garis rata-rata, inspektur hover; donat komposisi nilai stok; bar top produk; ring kepatuhan aturan margin.
- **Pengorderan ditingkatkan** — tab Draf/Riwayat berhitung, pencarian, medali pemasok, kesehatan stok berwarna.
- **Onboarding 4 langkah** — identitas toko → sumber data → impor Excel → pemberian margin; muncul otomatis saat database kosong.
- **Snapshot impor + diff**, **mesin profit dua lapis**, **level harga fleksibel maks. 5**, **antrean cetak otomatis**.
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

# 4. (Opsional) Data demo "Toko Bahagia" — 1.246 SKU aktif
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

# output: desktop/dist/RevData-Setup-2.3.1.exe
```

---

*made by Fahri Pratama*
