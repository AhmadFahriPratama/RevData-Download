# RevData — Download (v2.6.0 — Neobrutalism Kopi & Deepsearch iPos)

Repositori ini berisi **paket unduhan RevData v2.6.0** — **aplikasi Windows utuh (.exe)** yang mengubah ekspor Excel dari POS populer Indonesia (iPos, Ketoko, Moka, Olsera, Qasir, Majoo, Pawoon, Kasir Pintar) menjadi **database harga modern** berbasis SQLite/Prisma, lengkap dengan mesin profit tiga lapis, snapshot impor, dan mesin cetak tag harga adaptif.

> **Dari Ekspor Excel POS menjadi Database Modern — setiap harga terpantau marginnya, setiap label rak selalu akurat.**

## Unduh

### Aplikasi Windows (direkomendasikan)
- **Installer .exe (langsung):** [RevData-Setup-2.6.0.exe](https://github.com/AhmadFahriPratama/RevData-Download/releases/download/v2.6.0/RevData-Setup-2.6.0.exe) (~127 MB)
- **GitHub Release:** https://github.com/AhmadFahriPratama/RevData-Download/releases/latest

### Source Code
- **File ZIP (langsung):** [RevData-v2.6.0-source.zip](https://github.com/AhmadFahriPratama/RevData-Download/releases/download/v2.6.0/RevData-v2.6.0-source.zip)
- **Repo source (privat):** https://github.com/AhmadFahriPratama/RevData

## Cara Install Aplikasi Windows

1. Unduh **RevData-Setup-2.6.0.exe**
2. Jalankan — ikuti wizard berbahasa Indonesia: **sambutan bermerek → perjanjian lisensi → pilih folder → pemasangan**
3. Pada halaman penyelesaian, centang **"Jalankan RevData sekarang"**
4. Pemakaian pertama: wizard **onboarding 4 langkah** — identitas toko → **mode penjualan & level harga** (satu harga / level / rentang / jumlah) → impor Excel (**barang pak & barcode kedua terdeteksi otomatis**) → **margin per jenis dengan saran otomatis dari file**

> Catatan: bila Windows SmartScreen muncul peringatan, klik **More info → Run anyway** (installer belum ditandatangani digital). Data tersimpan lokal di `%APPDATA%\RevData` — uninstall tidak menghapus data Anda.

## Catatan v2.6.0 — Neobrutalism Kopi + Deepsearch iPos DATAITEM

### Antarmuka Baru: Neobrutalism Cokelat-Putih
- **Bahasa visual diganti total**: kertas krem hangat, kartu putih bergaris tinta 2 px, **bayangan cetak keras** (offset 3–5 px, tanpa kabur), tombol yang **turun saat ditekan** — Neobrutalism minimalis dengan palet **cokelat kopi & putih**.
- Mode malam ikut dirancang ulang: papan cokelat gelap + garis krem, kontras dijaga di seluruh modul.
- Logo, splash, layar pemuat, dan layar pemulihan mengikuti bahasa baru.

### Perbaikan "Stuck Disini" — Tuntas
- **Layar kosong setelah splash** kini mustahil terjadi: setelah splash selesai selalu ada layar "Memeriksa data toko…".
- Pengecekan toko berbatas waktu 9 detik + **3 percobaan otomatis** (SQLite terkunci antivirus tidak lagi membuat aplikasi buntu).
- **Watchdog 25 detik** memaksa cek ulang bila fase splash tak kunjung berganti.

### Deepsearch iPos DATAITEM — Semantik Kolom Dibenarkan
Analisa penuh 2.275 baris file `DATAITEM` mengungkap arsitektur kolom iPos yang kini diikuti tepat:
- **HJ1..HJ4** = harga *eceran* per satuan 1..4 — **HJ2 adalah harga PAK retail, bukan harga bakul**. Versi lama salah memetakan HJ2 → harga bakul sehingga bakul kena harga pak yang lebih mahal. Kini **harga bakul diambil dari HJ2_1** (harga level pelanggan-2 untuk satuan 1).
- **HJ2_1..HJ6_4** = harga **level pelanggan** (bakul tier) per satuan — siap untuk toko dengan banyak tier bakul.
- **Harga PAK** (HJ2) dipakai sebagai **tier jumlah "≥ 1 pak"** bila per-pcs lebih murah (contoh: 12 pcs @ Rp 34.500 = Rp 2.875/pcs < Rp 3.000 eceran) — tag harga otomatis menampilkan tangga "≥12 Rp 34.500".
- **STOKMIN → reorder point** (2.274 produk) → **draf pesanan pemasok otomatis** (stok ≤ minimum langsung masuk Pemesanan).
- **Margin riil per jenis** dihitung langsung dari file ((HJ1 − HARGAPOKOK1) / HARGAPOKOK1) untuk **55 jenis** — contoh nyata: ATK 70,1% · MAINAN 51,9% · KACAMATA 53,3% · SERAGAM SEKOLAH 24,5%. Satu klik "Terapkan ke tabel" mengisi margin minimum defensif (60% dari rata-rata riil) — tidak perlu lagi menebak margin.
- **Barang pak & barcode EAN ke-2** terdeteksi dari SATUAN2/KONVERSI2/BARCODE2 (83 dari kolom + 136 dari nama; barcode pak EAN 79 + kode internal EC-/PK- 85).

## Fitur Utama

- **Impor pintar**: deteksi preset iPos DATAITEM v5 (66 kolom, header baris-2), pemetaan manual fleksibel, validasi VR-01..VR-12, ambang penolakan 5%, laporan baris ditolak (.xlsx).
- **Mesin profit 3 lapis**: level harga → margin per jenis → rentang harga beli global; setiap harga diuji otomatis, status lolos/peringatan/dipertahankan.
- **4 mode penjualan**: satu harga, level harga (bakul + syarat min qty), rentang harga (nego), berdasar jumlah (tangga otomatis dari data pak).
- **Mesin tag harga adaptif**: 8 preset ukuran (roll 48×25..40, A4 30×50..50×75, barcode 32×20), pratinjau WYSIWYG mm-presisi, PDF vektor (pdf-lib) identik pratinjau, cetak langsung, strip uji skala 1:1, antrean cetak ulang otomatis saat harga berubah.
- **Pemesanan pemasok**: draf otomatis dari reorder point, estimasi biaya, salin WhatsApp, ekspor Excel, PDF berkop.
- **Mode pribadi**: satu klik menyembunyikan saldo/angka uang (blur) agar tak terbaca khalayak umum.
- **Pemulihan mandiri**: `/api/kesehatan` + perbaikan skema otomatis ber-backup bila database dari versi lama.

## Verifikasi yang Sudah Dilakukan (v2.6.0)

- Impor nyata file DATAITEM 2.275 baris: **0 ditolak**, 219 barang pak terdeteksi, snapshot v1 dibuat.
- Harga bakul AMTA009 kini **Rp 3.000** (bukan Rp 34.500 harga pak) — sesuai semantik iPos.
- 74 produk mendapat tier jumlah pak; 2.274 produk mendapat reorder point dari STOKMIN.
- Tag harga AMTA009: harga unit, info "1 Pak = 12 Pcs", tangga "≥12 Rp 34.500", barcode — cetak PDF sukses.
- Margin per jenis saran otomatis (55 jenis) diterapkan dari file.
- Lint & typecheck bersih; seluruh modul diverifikasi di browser (terang + malam).

## Riwayat Versi

- **v2.6.0** — Neobrutalism Kopi (cokelat-putih), tuntas masalah stuck, deepsearch semantik kolom iPos (harga bakul HJ2_1, tier pak, STOKMIN→reorder, margin riil per jenis).
- **v2.5.0** — perbaikan final startup: jendela utama selalu terbuka, skema DB lama diperbaiki otomatis.
- **v2.4.x** — Warisan Karamel (palet oren-cokelat-putih), installer profesional.
- **v2.3** — installer Windows branded NSIS, splash bermerek.
- **v2.2** — mesin tag harga adaptif v2.1 + antrean cetak.
- **v2.1** — mesin profit tiga lapis + snapshot impor.

---

Made by **Fahri Pratama**
