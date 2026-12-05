# RevData — Download (v3.0.0 — Monster Update: Backup iPos)

Repositori ini berisi **paket unduhan RevData v3.0.0** — **aplikasi Windows utuh (.exe)** yang kini dapat mengimpor **file backup resmi iPos (.i5bu)** — database utama iPos itu sendiri, bukan lagi sekadar ekspor Excel — menjadi **database harga modern** berbasis SQLite/Prisma, lengkap dengan riwayat harga beli, riwayat aktivitas per pengguna, directory pemasok kaya, mesin profit tiga lapis, snapshot impor, mesin cetak tag harga adaptif, pemesanan, dan konsol audit data.

> **Dari Backup iPos menjadi Database Modern — seluruh isi backup bisa berfungsi, tidak ada data yang diperlakukan sepihak.**

## Unduh

### Aplikasi Windows (direkomendasikan)
- **Installer .exe (langsung):** [RevData-Setup-3.0.0.exe](https://github.com/AhmadFahriPratama/RevData-Download/releases/download/v3.0.0/RevData-Setup-3.0.0.exe) (±114 MB)
- **GitHub Release:** https://github.com/AhmadFahriPratama/RevData-Download/releases/tag/v3.0.0

### Source code
- [RevData-3.0.0-source.zip](https://github.com/AhmadFahriPratama/RevData-Download/releases/download/v3.0.0/RevData-3.0.0-source.zip) (±2,3 MB)

## Apa Baru di v3.0.0 — Monster Update

### Backup iPos = Sumber Data Utama
- Impor file **.i5bu** langsung (backup database iPos — PostgreSQL custom dump). Parser TypeScript murni: **104 tabel, 28.318 baris dibaca < 1 detik**, tanpa binari tambahan, **dibaca 100% lokal** (tidak ada data dikirim keluar).
- Jalur Excel tetap tersedia sebagai pilihan kedua.

### 3 Modul Baru
| Modul | Isi |
|---|---|
| **Riwayat Beli** | Buku besar harga pokok dari invoice pembelian iPos: timeline harga per produk, pembanding harga antar pemasok (chip termurah + selisih %), deteksi kenaikan harga ≥ 5% → saran label baru. |
| **Aktivitas** | Riwayat peristiwa per pengguna dari log iPos (Tambah/Edit/Hapus produk & pemasok, transaksi, login) + sinyal keamanan (percobaan password salah). Kartu produk menampilkan *terakhir diubah oleh siapa, di komputer mana*. |
| **Pemasok** | Directory pemasok kaya: kontak, rekening & termin, jumlah produk per pemasok, total beli kumulatif, tanggal beli terakhir. |

### Data yang Kini Hidup dari Backup
- Produk: lokasi rak, konsinyasi, keterangan, barcode native iPos (EC-/PK-), barcode EAN, kemasan PAK/DUS dengan barcode kedua.
- 6 level harga dengan nama otomatis dari grup pelanggan iPos (Umum, Bronze, Silver, Gold) — dapat diedit saat impor.
- Tier harga grosir (quantity break) otomatis dari harga jumlah iPos.
- Profil toko otomatis (nama, alamat, WhatsApp) dari konfigurasi iPos.
- Margin per jenis produk di-default-kan otomatis dari rata-rata margin nyata data.

### Wizard Impor 4 Langkah
Pilih file → **Preview lengkap** (produk/harga/pemasok/riwayat/aktivitas/penjualan + daftar jujur tabel kosong per kelompok) → **Konfirmasi** (mode Gabung/Ganti, nama level) → **Progress & hasil** (snapshot otomatis, impor ulang = tanpa duplikasi).

### Kejujuran Data
Penjualan kasir yang tidak tersinkron dan 60 tabel kosong (pembayaran, kas, promo, serial, dll.) **dilaporkan transparan** di wizard — RevData tidak mengimpor yang tidak ada, dan tidak mengada-ada.

### UI/UX Diterbikan
Navigasi 11 modul bergrup (RINGKASAN · KATALOG · RIWAYAT · OPERASIONAL · KUALITAS DATA), pill inti + menu Lainnya, mode malam, responsif 390px, Mode Pribadi.

---

## Cara Pakai (3 langkah)
1. Buka iPos → menu **Backup** → buat backup (file `.i5bu`).
2. Buka RevData → **Beranda → Backup iPos** → pilih file → Analisa → Impor.
3. Semua modul terisi otomatis: Produk, Harga, Riwayat Beli, Aktivitas, Pemasok, Label, Audit, Laporan.

> Privasi: file backup dibaca sepenuhnya di komputer Anda. Tidak ada data yang dikirim ke internet. Password user di backup **dibuang saat parsing** dan tidak pernah tersimpan.

---

## Fitur Inti (v2.9.0 tetap)
- Mesin profit tiga lapis: level harga → rentang per jenis → margin per jenis.
- Uji harga otomatis + antrean cetak label + preset tag 48×25 s.d. 50×75 + kemasan multi-baris.
- Pemesanan pemasok dari reorder point + barcode internal EC-/PK- scan-aware.
- Audit data: 11+ cek (barcode, margin, tangga grosir, duplikat, data yatim, dsb).
- Snapshot impor: setiap perubahan harga/stok terlacak per versi.

---

**Balrev Dev** · Repo privat: github.com/AhmadFahriPratama/RevData
