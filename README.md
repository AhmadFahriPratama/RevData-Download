# RevData — Download (v4.1.0 — Siap Darurat)

Repositori ini berisi **paket unduhan RevData v4.1.0** — **aplikasi Windows utuh (.exe)** yang mengimpor **file backup resmi iPos (.i5bu)** menjadi **database harga modern** berbasis SQLite/Prisma. v4.0.0 mengeksekusi seluruh data backup sampai ke akarnya (pengaturan level harga, audit 20 cek, analitik opname, mesin integritas anti-kecurangan, tag harga 4 kategori barcode, tema Tinta-Kertas) — kini v4.1.0 menambah **Mode Kasir Darurat** dengan checklist *"Sudah diinput ke iPos"*, **ekspor temuan audit ke CSV**, perapian teks antarmuka seluruh modul, dan hierarki KPI/grafik Beranda.

> **Dari Backup iPos menjadi Database Modern — iPos terkendala? Kasir tetap jalan; begitu pulih, semua transaksi mudah diinput ulang.**

## Unduh

### Aplikasi Windows (direkomendasikan)
- **Installer .exe (langsung):** [RevData-Setup-4.1.0.exe](https://github.com/AhmadFahriPratama/RevData-Download/releases/download/v4.1.0/RevData-Setup-4.1.0.exe) (±109 MB)
- **GitHub Release:** https://github.com/AhmadFahriPratama/RevData-Download/releases/tag/v4.1.0

### Source code
- [RevData-source-v4.1.0.zip](https://github.com/AhmadFahriPratama/RevData-Download/releases/download/v4.1.0/RevData-source-v4.1.0.zip) (±3,1 MB)

## Apa Baru di v4.1.0 — Siap Darurat

### 1. Kasir Darurat — Daftar Penjualan + Checklist "Sudah diinput ke iPos"
- **Pemakaian**: mode darurat sementara saat iPos utama tidak bisa diakses. Semua transaksi terekam di RevData, lalu **diinput ulang secara manual ke iPos** setelah pulih (tanpa integrasi API).
- Daftar penjualan darurat: nomor transaksi (`KD-YYYYMMDD-NNN`), tanggal/waktu, kasir, rincian item (nama, qty, harga), cara bayar (Tunai/QRIS/Transfer/Lain), dan total.
- Checklist per transaksi **"Sudah diinput ke iPos"** — status, waktu, dan pencatat tersimpan; bisa dibuka kembali (uncheck) dengan konfirmasi singkat.
- Tab filter **Semua | Belum Diinput | Sudah Diinput** + progres ("X dari Y sudah diinput") + total yang belum masuk iPos.
- Tombol **Salin** — rincian transaksi siap tempel ke iPos.
- Urutan default: yang **paling lama belum diinput** tampil di atas; yang sudah diinput tampil pudar (tetap tersimpan, tidak dihapus).
- Tersimpan di database — aman dari refresh dan kondisi offline.

### 2. Ekspor Temuan Audit ke CSV
- Hasil audit kini bisa diekspor ke **CSV** — siap dilampirkan ke laporan atau dibuka di spreadsheet.

### 3. Perapian Teks Antarmuka Seluruh Modul
- UX writing menyeluruh: label tombol pendek dan konsisten, pesan galat memuat masalah + cara perbaiki, istilah diseragamkan di semua modul.

### 4. Hierarki KPI & Grafik Beranda
- KPI di atas, grafik utama menyusul; label sumbu & satuan (Rp/unit), tooltip angka berformat Indonesia, palet konsisten tema Tinta-Kertas.

---

## Fitur v4.0.0 — Maksimal (tetap)
- **Pengaturan Level Harga** — jumlah level aktif 2–6 + nama tiap level; perubahan tak pernah menghapus data; dampak berantai ke Audit, Harga, Tag, Laporan.
- **Audit 20 cek dalam 5 keluarga** (Identitas · Harga · Perilaku · Konsistensi · Konfigurasi) dengan Mode Sederhana ↔ Lengkap.
- **Analitik Stock Opname** — papan frekuensi, koreksi buta, keterkaitan kasir↔opname, kinerja per periode.
- **Mesin Integritas Anti-Kecurangan** — 14 aturan (R1–R14), skor berlabel Aman→Kritis, dialog bukti per entri. Prinsip: *"Skor menunjuk, manusia memutuskan."*
- **Tag Harga v4** — 4 kategori barcode dengan angka nyata: A · EAN-13 (611), B · ECER/PAK (123), C · Gabungan (19), D · Tanpa Barcode (1.821) + pratinjau skala 1:1 dan sejarah cetak per item.
- **Tema Tinta-Kertas** — monokrom hitam-putih, Mode Terang & Gelap penuh, loading remake (kerangka meniru konten, Denyut Angka).

## Fitur Inti (tetap sejak v3.x)
- **Impor backup iPos .i5bu** — parser TypeScript murni: 104 tabel dibaca < 1 detik, **100% lokal** (tidak ada data keluar).
- **Riwayat Beli + Pemasok** — timeline harga pokok, pembanding antar pemasok, kontak & rekening.
- **Harga pak eksplisit per level** — dibaca langsung dari baris satuan kemasan iPos (422/468 terverifikasi).
- **Kartu stok FIFO + HPP aktual** dari `tbl_item_im`/`tbl_item_ik`.
- **Nota kasir dipulihkan dari log** — termasuk yang dihapus di iPos.
- **Tracking Kasir / SPV / Opname / Pengguna** dari log aktivitas (timeline, rekonsiliasi, matriks hak akses).
- **Cetak tag thermal pasti keluar kertas** + **harga jumlah** dengan margin per tier.

## Cara Pakai (3 langkah)
1. Buka iPos → menu **Backup** → buat backup (file `.i5bu`).
2. Buka RevData → **Beranda → Impor Backup iPos** → pilih file → Analisa → Impor.
3. Semua modul terisi otomatis: Produk, Harga, Riwayat Beli, Aktivitas, Pemasok, Label, Audit, Laporan — dan **Kasir Darurat** siap dipakai saat iPos terkendala.

> Privasi: file backup dibaca sepenuhnya di komputer Anda. Tidak ada data yang dikirim ke internet. Password user di backup **dibuang saat parsing** dan tidak pernah tersimpan.

> Pemutakhiran dari v4.0.0: cukup instal — **database lama di-upgrade otomatis** (tabel `PenjualanKasir` & `PenjualanKasirItem` ditambah) tanpa kehilangan data.

---

**Balrev Dev** · Repo privat: github.com/AhmadFahriPratama/RevData
