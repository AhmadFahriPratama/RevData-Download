# RevData — Download (v2.7.0 — Professional Sync)

Repositori ini berisi **paket unduhan RevData v2.7.0** — **aplikasi Windows utuh (.exe)** yang mengubah ekspor Excel dari POS populer Indonesia (iPos, Ketoko, Moka, Olsera, Qasir, Majoo, Pawoon, Kasir Pintar) menjadi **database harga modern** berbasis SQLite/Prisma, lengkap dengan mesin profit tiga lapis, snapshot impor, dan mesin cetak tag harga adaptif.

> **Dari Ekspor Excel POS menjadi Database Modern — setiap harga terpantau marginnya, setiap label rak selalu akurat.**

## Unduh

### Aplikasi Windows (direkomendasikan)
- **Installer .exe (langsung):** [RevData-Setup-2.7.0.exe](https://github.com/AhmadFahriPratama/RevData-Download/releases/download/v2.7.0/RevData-Setup-2.7.0.exe) (~122 MB)
- **GitHub Release:** https://github.com/AhmadFahriPratama/RevData-Download/releases/latest

### Source Code
- **File ZIP (langsung):** [RevData-v2.7.0-source.zip](https://github.com/AhmadFahriPratama/RevData-Download/releases/download/v2.7.0/RevData-v2.7.0-source.zip)
- **Repo source (privat):** https://github.com/AhmadFahriPratama/RevData

## Cara Install Aplikasi Windows

1. Unduh **RevData-Setup-2.7.0.exe**
2. Jalankan — ikuti wizard berbahasa Indonesia: **sambutan bermerek → perjanjian lisensi → pilih folder → pemasangan**
3. Pada halaman penyelesaian, centang **"Jalankan RevData sekarang"**
4. Pemakaian pertama: wizard **onboarding 4 langkah** — identitas toko → **mode penjualan & level harga** (satu harga / level / rentang / jumlah) → impor Excel (**barang pak & barcode kedua terdeteksi otomatis**) → **margin per jenis dengan saran otomatis dari file**

> Catatan: bila Windows SmartScreen muncul peringatan, klik **More info → Run anyway** (installer belum ditandatangani digital). Data tersimpan lokal di `%APPDATA%\RevData` — uninstall tidak menghapus data Anda.

## Catatan v2.7.0 — Professional Sync

### Rentang Profit Per Jenis (bukan global lagi)
- **Rentang profit kini per jenis**: setiap jenis punya rentang sendiri berbentuk band harga beli → margin minimum + **opsi band harga jual** (saran harga di-clamp ke band pasar).
- Rentang global dihapus; mesin uji margin kini berprioritas: **level harga → rentang per jenis → margin per jenis**.
- Pengaturan tersimpan permanen di database (tabel `MarginJenisRange`).

### Barcode Internal EC- / PK- (Prefix Bisa Diubah)
- Barcode kedua internal: **PCS = `EC-<KODE ITEM>`**, **PAK = `PK-<KODE ITEM>`**.
- **Prefix bisa diubah kapan saja**, terapkan massal satu klik, hasil scan otomatis dikenali di semua modul.

### Sinkronisasi Excel Maksimal — 32/66 Kolom Terpakai
- Kolom iPos DATAITEM kini dimanfaatkan penuh: **MEREK, TIPE, SUPPLIER, HJ3–HJ4, HARGAPOKOK2–4, SATUAN3/4, BARCODE3/4, HJ3_1–HJ6_1** (level pelanggan L3–L6 masuk otomatis), kemasan JSON, dan laporan kolom terpakai per file.
- Impor batched: **2.275 baris ±7 detik**.
- **Ekspor round-trip**: database diekspor ke Excel dan bisa diimpor ulang tanpa kehilangan data.

### Tag Harga: Cetak Profesional
- **Teks angka EAN-13** (13 digit) tampil di bawah garis barcode — elemen "Teks barcode EAN" (aktif/skala) di editor kustom; pratinjau WYSIWYG SVG identik dengan PDF.
- **Ukuran kertas printer penuh**: A4/A5/B5/Letter/Legal/F4/roll 58/80/kustom 30–600 × 30–1200 mm, margin kertas 5–20 mm.
- **Posisi blok label** di kertas: kiri/tengah/kanan × atas/tengah/bawah + pratinjau tata letak mini (kapasitas label per lembar/roll dihitung real-time, rumus identik PDF).
- **Cetak tidak lagi membekukan aplikasi**: dialog pilih "yang muat / semua", fallback buka PDF, preferensi cetak tersimpan antar sesi.
- **Antrean label divirtualisasi** — daftar instan meski 10.000 label.

### Panel Pratinjau Tag Harga Baru
- Panel pratinjau dirancang ulang: **pratinjau langsung per label**, kontrol ukuran/zoom, dan tampilan yang mengikuti bahasa visual Neobrutalism.

### Audit Ringan / Berat / Fatal
- Halaman Audit mengklasifikasi masalah data: **Ringan / Berat / Fatal**, dengan aturan pemilik: *nama sama + harga sama + kode beda = Ringan*.
- Ringan bisa diabaikan, Berat butuh konfirmasi, Fatal diblokir dari ekspor/cetak.

### Dashboard & UI
- **Angka dashboard tidak meluber lagi** — uang diformat singkat (Rp 2,8 M) dengan tooltip rinci; widget kesehatan sinkronisasi.
- **Transisi antar modul fade-slide halus**, loading overlay dipoles (kurva lembut, tidak kaku lagi), dukungan `reduced-motion`.
- **UI profesional minimalis**: kalimat pembantu dibuang, yang tersisa hanya yang perlu.
- **Impor supplier** Excel/CSV: deteksi header otomatis + pratinjau + 6 kolom lengkap.
- **Loading halus**: skeleton produk V20 (napas + sapuan cahaya stagger), layar pasca-splash cincin ganda fluid, splash +kilau medali, tanda tangan **"Dikembangkan oleh Fahri Pratama"** fade in-out gaya intro studio.

## Fitur Utama

- **Impor pintar**: deteksi preset iPos DATAITEM v5 (66 kolom, header baris-2), pemetaan manual fleksibel, validasi VR-01..VR-12, ambang penolakan 5%, laporan baris ditolak (.xlsx).
- **Mesin profit 3 lapis**: level harga → rentang per jenis → margin per jenis; setiap harga diuji otomatis, status lolos/peringatan/dipertahankan.
- **4 mode penjualan**: satu harga, level harga (bakul + syarat min qty), rentang harga (nego), berdasar jumlah (tangga otomatis dari data pak).
- **Mesin tag harga adaptif**: 8 preset ukuran (roll 48×25..40, A4 30×50..50×75, barcode 32×20), pratinjau WYSIWYG mm-presisi, PDF vektor (pdf-lib) identik pratinjau, cetak langsung, strip uji skala 1:1, antrean cetak ulang otomatis saat harga berubah.
- **Pemesanan pemasok**: draf otomatis dari reorder point, estimasi biaya, salin WhatsApp, ekspor Excel, PDF berkop.
- **Mode pribadi**: satu klik menyembunyikan saldo/angka uang (blur) agar tak terbaca khalayak umum.
- **Pemulihan mandiri**: `/api/kesehatan` + perbaikan skema otomatis ber-backup bila database dari versi lama.

## Verifikasi yang Sudah Dilakukan (v2.7.0)

- Impor nyata DATAITEM 2.275 baris batched ±7 detik, 32/66 kolom terpakai.
- Rentang profit per jenis: uji margin berjalan level → rentang jenis → margin jenis, saran di-clamp ke band harga jual.
- Barcode internal EC-/PK-: prefix diubah, terapkan massal, scan dikenali di modul harga & tag harga.
- Tag harga: teks EAN-13 di bawah barcode muncul di pratinjau & PDF; ukuran kertas kustom + posisi label menghitung kapasitas lembar dengan benar.
- Cetak tidak membekukan aplikasi pada antrean besar (dialog muat/semua + fallback PDF).
- Audit: kasus nama sama/harga sama/kode beda diklasifikasi Ringan.
- Dashboard: angka besar tampil utuh (format singkat) tanpa meluber keluar kartu.
- Lint bersih; seluruh modul diverifikasi di browser (terang + malam).

## Riwayat Versi

- **v2.7.0** — Professional Sync: rentang profit per jenis + band harga jual opsional, barcode internal EC-/PK- prefix editable, sinkronisasi Excel 32/66 kolom, teks EAN-13, ukuran kertas & posisi label, cetak non-blokir, antrean virtual 10k label, audit Ringan/Berat/Fatal, loading halus & transisi fade-slide, impor supplier, ekspor round-trip.
- **v2.6.0** — Neobrutalism Kopi (cokelat-putih), tuntas masalah stuck, deepsearch semantik kolom iPos (harga bakul HJ2_1, tier pak, STOKMIN→reorder, margin riil per jenis).
- **v2.5.0** — perbaikan final startup: jendela utama selalu terbuka, skema DB lama diperbaiki otomatis.
- **v2.4.x** — Warisan Karamel (palet oren-cokelat-putih), installer profesional.
- **v2.3** — installer Windows branded NSIS, splash bermerek.
- **v2.2** — mesin tag harga adaptif v2.1 + antrean cetak.
- **v2.1** — mesin profit tiga lapis + snapshot impor.

---

Made by **Fahri Pratama**
