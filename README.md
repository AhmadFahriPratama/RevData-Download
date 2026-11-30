# RevData — Source Code Download (v2.2)

Repositori ini berisi **paket unduhan source code aplikasi RevData v2.2 — Liquid Glass Edition** — aplikasi web (Next.js 16) yang mengubah ekspor Excel dari POS populer Indonesia (iPos, Ketoko, Moka, Olsera, Qasir, Majoo, Pawoon, Kasir Pintar) menjadi **database harga modern** berbasis SQLite/Prisma, lengkap dengan mesin profit, snapshot impor, dan mesin cetak tag harga.

> **Dari Ekspor Excel POS menjadi Database Modern — setiap harga terpantau marginnya, setiap label rak selalu akurat.**

## Unduh

- **File ZIP (langsung):** [RevData-v2.2-source.zip](https://github.com/AhmadFahriPratama/RevData-Download/raw/main/RevData-v2.2-source.zip)
- **GitHub Release (terbaru):** https://github.com/AhmadFahriPratama/RevData-Download/releases/latest

## Fitur Ringkas

- **Tema Liquid Glass Sapphire** — glassmorphism + neumorphism ala aplikasi desktop premium: kabut perak, kartu kaca dengan bingkai kilau spekular, orb cahaya ambien, dock navigasi terkategori, aksen Royal Sapphire.
- **Custom loading "made by Fahri Pratama"** — overlay kaca dengan medali cincin VSync berputar + animasi logo loading di splash screen; tampil saat impor Excel dan generate draf pesanan.
- **Mode Pribadi (tutup saldo)** — satu klik ikon mata di topbar menyembunyikan seluruh nilai uang/saldo menjadi `Rp ••••••` agar tidak terbaca khalayak umum; pilihan bertahan antar sesi.
- **Grafik dimaksimalkan** — margin mingguan 3 seri interaktif (Umum/Bakul/Grosir Kota) dengan grid, garis rata-rata, dan inspektur hover; donat komposisi nilai stok per kategori; bar top produk berdasarkan nilai stok; ring kepatuhan aturan margin.
- **Pengorderan ditingkatkan** — tab Draf/Riwayat berhitung, pencarian pemasok/produk/SKU, medali inisial pemasok, kolom kesehatan stok berwarna (kritis/menipis/aman), ringkasan jumlah item & unit.
- **Onboarding 4 langkah** — identitas toko → sumber data → impor Excel → pemberian margin; muncul otomatis saat database kosong.
- **Snapshot impor + diff** — setiap impor membuat snapshot versi dengan tabel perubahan (tambah/ubah/hilang) sebelum commit ke database.
- **Mesin profit dua lapis** — rentang margin global + margin khusus per level harga; saran harga otomatis dari harga beli.
- **Level harga fleksibel maks. 5** — termasuk level bakul/grosir dengan syarat minimal pembelian.
- **Daftar Perhatian margin** — produk di bawah margin: Terima Saran / Pertahankan / harga manual, tercatat di log harga.
- **Antrean cetak otomatis** — produk baru/berubah harga masuk antrean label secara otomatis.
- **Mesin tag harga v2.1 (mesin adaptif)** — rumus proporsional + rantai degradasi 5 langkah menjamin label tak pernah overflow.
- **8 template bawaan + preset kustom 9 zona** — ekspor/impor preset dalam format JSON.
- **Preset roll 58 mm & A4** — dukungan printer termal 58 mm dan lembar A4 (30×50, 40×60, 50×75, barcode 32×20).
- **Ekspor PDF vektor font ter-embed** + **Strip Uji Cetak 58 mm** untuk verifikasi skala 1:1.
- **Asisten pengadaan** — draf pesanan otomatis dari reorder point, alur kirim/terima barang, ekspor WhatsApp/XLSX/PDF berkop.
- **Laporan xlsx / md / txt** — perubahan harga, margin, stok, log harga.

## Tech Stack

Next.js 16 (App Router) · TypeScript 5 · Tailwind CSS 4 + shadcn/ui · Prisma + SQLite · TanStack Query · Zustand · framer-motion · pdf-lib + fontkit (PDF vektor) · SheetJS · EAN-13 vektor implementasi sendiri · Plus Jakarta Sans.

## Cara Menjalankan

```bash
# 1. Ekstrak zip, masuk folder project, lalu instal dependensi
bun install

# 2. Buat file .env
echo 'DATABASE_URL="file:./db/custom.db"' > .env

# 3. Push skema Prisma ke SQLite
bun run db:push

# 4. (Opsional) Data demo "Toko Bahagia" — 1.246 SKU aktif, 3 level harga,
#    dua impor mingguan (87 perubahan), antrean 29 label
bun scripts/seed.ts

# 5. Jalankan dev server
bun run dev
# buka http://localhost:3000
```

- **Database kosong** → aplikasi menampilkan **wizard onboarding 4 langkah**.
- **Sudah di-seed** → langsung menerima dashboard dengan data demo **Toko Bahagia** (1.246 SKU).

## Catatan

Repositori source lengkap (**privat**) berisi dokumen **PRD v2.0** dan **Spesifikasi Desain Tag Harga v2.1** di folder `docs/`. Paket unduhan di repositori ini memuat source code aplikasi tanpa dokumen PRD.

**Versi: v2.2 — Liquid Glass Edition** (basis PRD v2.0 + Spesifikasi Desain Tag Harga v2.1).

---
*made by Fahri Pratama*
