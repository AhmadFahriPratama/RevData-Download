# RevData — Download (v3.2.0 — Cermat)

Repositori ini berisi **paket unduhan RevData v3.2.0** — **aplikasi Windows utuh (.exe)** yang mengimpor **file backup resmi iPos (.i5bu)** menjadi **database harga modern** berbasis SQLite/Prisma — kini dengan **akurasi konversi maksimal** (harga pak per level eksplisit, kartu stok FIFO, nota kasir dipulihkan dari log termasuk yang dihapus), **pelacakan kasir, SPV, dan stock opname**, cetak tag thermal yang pasti keluar kertas, harga jumlah dengan margin per tier, mesin profit tiga lapis, snapshot impor, dan konsol audit data.

> **Dari Backup iPos menjadi Database Modern — setiap harga terpantau marginnya, setiap label rak selalu akurat, setiap peran pengguna terlacak.**

## Unduh

### Aplikasi Windows (direkomendasikan)
- **Installer .exe (langsung):** [RevData-Setup-3.2.0.exe](https://github.com/AhmadFahriPratama/RevData-Download/releases/download/v3.2.0/RevData-Setup-3.2.0.exe) (±109 MB)
- **GitHub Release:** https://github.com/AhmadFahriPratama/RevData-Download/releases/tag/v3.2.0

### Source code
- [RevData-3.2.0-source.zip](https://github.com/AhmadFahriPratama/RevData-Download/releases/download/v3.2.0/RevData-3.2.0-source.zip) (±2,3 MB)

## Apa Baru di v3.2.0 — Cermat (Akurasi Data Maksimal)

Audit mendalam konversi backup iPos → database: **104/104 peta kolom cocok** dengan backup asli, lalu semua celah ditutup dan data yang dulu dibuang jadi fitur.

### 1. Harga Pak Eksplisit Per Level
Harga satuan PAK kini dibaca langsung dari baris L satuan kemasan iPos — terverifikasi **422 dari 468** harga pak **bukan** hasil konversi pcs × isi (mis. PAK 23.000 vs konversi 30.000). 78 produk membawa harga pak eksplisit; bug scan pak diperbaiki (estimasi kini harga level × isi, dulu dibagi isi).

### 2. Kartu Stok per Produk (Ledger FIFO)
Ledger masuk/keluar/sisa berjalan + **HPP aktual saat jual** dari `tbl_item_im` & `tbl_item_ik` (2.579 baris di backup contoh). Tampil di slide-over produk; **stok database ≠ sisa kartu iPos** ditandai (48 terdeteksi).

### 3. Nota Kasir Penuh — Termasuk yang Dihapus di iPos
Payload `datajson` di log menyimpan isi invoice lengkap: **8 nota dipulihkan, 4 di antaranya tercatat dihapus di iPos** — isi tetap hidup. Tab Kasir: klik invoice → dialog item, jumlah, harga, carabayar + chip "pulih dari log".

### 4. Verifikasi Jurnal & Perbaikan Akurasi Lain
- **Jurnal iPos**: 51/51 invoice seimbang, 48 cocok total nota — tampil di wizard.
- Tier penanda 900/901/999 harga-beda digugurkan (nilai terakhir menang).
- Barcode ber-spasi di-trim; timestamp dikunci WIB (+07:00).
- Riwayat baris-ganda dijumlahkan; pemasok upsert by kode iPos.
- Konfigurasi iPos (HPP FIFO · PPN Include) + versi aplikasi tampil di wizard.
- Privasi: hash sandi dibuang di parser; memori hemat (tabel non-esensial tak disimpan).

## Apa Baru di v3.1.0 — Pantau Penuh

### 1. Impor Database Excel Dihapus
Backup iPos `.i5bu` kini menjadi **satu-satunya sumber data**. Onboarding kini satu jalur: wizard backup iPos. Angka "Ditolak" wizard kini jujur — tabel kosong tidak lagi dihitung gagal.

### 2. Tracking Kasir / SPV / Stock Opname dari Log Aktivitas
Modul **Aktivitas** kini 4 tab:

| Tab | Isi |
|---|---|
| **Timeline** | Seluruh peristiwa log per user (4.697 di backup contoh); filter baru **komputer** + **rentang tanggal**; chip shift kasir, izin SPV, nomor nota. |
| **Kasir** | Invoice kasir terdeteksi di log (PENJUALAN_KASIR) + **rekonsiliasi** "8 terdeteksi di log · 1 tersinkron penuh" + statistik penjualan per kasir + shift. |
| **Opname** | Riwayat stock opname iPos: jumlah sistem → fisik, selisih ±, **pelaku opname**, **SPV pengizinkan**, komputer, periode. |
| **Pengguna** | Akun iPos + statistik aktivitas per user (pertama/terakhir aktif, komputer, gagal login) + **matriks hak akses per grup** dari `tbl_userg`/`tbl_userakses` (mis. ADMINISTRATOR 158 modul, SUPERVISOR 77, KASIR 12). |

Log aktivitas kini juga menyimpan **shift kasir**, **userizin** (siapa yang mengizinkan — jejak approval SPV), dan **nomor nota**.

### 3. Cetak Tag Thermal — Pasti Keluar Kertas
Perbaikan akar masalah "print tidak keluar output dari printer thermal": job cetak kini menyertakan **pageSize mikron sesuai ukuran kertas** + margin none, PDF dikirim via **file temp** (bukan data:URL), jeda muat dokumen, **validasi nama printer**, dan **semua hasil tercatat di `revdata.log`** — tak ada lagi job "sukses" tapi kertas tidak keluar.

### 4. Harga Jumlah Ditingkatkan
- **Konversi tier diperbaiki**: kolom `jmlsampai` iPos adalah batas ATAS — sebelumnya diimpor salah sehingga harga grosir tak terjangkau (harus beli ≥900 pcs!); kini benar: **1–11 pcs Rp 74.500 · ≥12 pcs Rp 73.500** (terverifikasi 222 produk).
- Tier berlabel satuan: **≥1 PAK Rp 102.000**; maksimal 8 tier.
- **Margin per tier live** di editor produk — chip rugi/peringatan/lolos + pratinjau tag dari draf.
- Tab baru **Tangga Jumlah** di Harga & Profit + cek audit **Tier Jumlah Jual Rugi**.
- Chip model harga (JUMLAH/LEVEL/RENTANG/SATUAN) + filter di daftar produk; tangga ikut tercetak dari **Antrean Cetak**.

---

## Fitur v3.0.0 (tetap)
- **Impor backup iPos .i5bu** — parser TypeScript murni: 104 tabel, dibaca < 1 detik, **100% lokal** (tidak ada data keluar).
- **Riwayat Beli** — timeline harga pokok per produk + pembanding antar pemasok.
- **Pemasok** — directory kaya: kontak, rekening & termin, total beli kumulatif.
- Wizard impor 4 langkah dengan preview + kejujuran tabel kosong; snapshot versi & diff.

## Cara Pakai (3 langkah)
1. Buka iPos → menu **Backup** → buat backup (file `.i5bu`).
2. Buka RevData → **Beranda → Impor Backup iPos** → pilih file → Analisa → Impor.
3. Semua modul terisi otomatis: Produk, Harga, Riwayat Beli, **Aktivitas (Timeline/Kasir/Opname/Pengguna)**, Pemasok, Label, Audit, Laporan.

> Privasi: file backup dibaca sepenuhnya di komputer Anda. Tidak ada data yang dikirim ke internet. Password user di backup **dibuang saat parsing** dan tidak pernah tersimpan.

> Pemutakhiran dari v3.0: cukup instal — **database lama di-upgrade otomatis** (skema v6) tanpa kehilangan data. Impor ulang backup iPos untuk mengisi tab Kasir/Opname/Pengguna + memperbaiki tier harga jumlah.

---

**Balrev Dev** · Repo privat: github.com/AhmadFahriPratama/RevData
