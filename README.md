# RevData — Download (v2.9.0 — Maximum Polish)

Repositori ini berisi **paket unduhan RevData v2.9.0** — **aplikasi Windows utuh (.exe)** yang mengubah ekspor Excel dari POS populer Indonesia (iPos, Ketoko, Moka, Olsera, Qasir, Majoo, Pawoon, Kasir Pintar) menjadi **database harga modern** berbasis SQLite/Prisma — dengan mesin profit tiga lapis, snapshot impor, mesin cetak tag harga adaptif, pemesanan pemasok, dan konsol audit data.

> **Dari Ekspor Excel POS menjadi Database Modern — setiap harga terpantau marginnya, setiap label rak selalu akurat.**

## Unduh

### Aplikasi Windows (direkomendasikan)
- **Installer .exe (langsung):** [RevData-Setup-2.9.0.exe](https://github.com/AhmadFahriPratama/RevData-Download/releases/download/v2.9.0/RevData-Setup-2.9.0.exe) (±114 MB — lebih ramping dari versi sebelumnya)
- **GitHub Release:** https://github.com/AhmadFahriPratama/RevData-Download/releases/latest

### Source Code
- **File ZIP (langsung):** [RevData-v2.9.0-source.zip](https://github.com/AhmadFahriPratama/RevData-Download/releases/download/v2.9.0/RevData-v2.9.0-source.zip)
- **Repo source (privat):** https://github.com/AhmadFahriPratama/RevData

## Cara Install Aplikasi Windows

1. Unduh **RevData-Setup-2.9.0.exe**
2. Jalankan — ikuti wizard berbahasa Indonesia: **sambutan bermerek → perjanjian lisensi → pilih folder → pemasangan**
3. Pada halaman penyelesaian, centang **"Jalankan RevData sekarang"**
4. Pemakaian pertama: wizard **onboarding 4 langkah** — identitas toko → sumber data & level harga → impor Excel (barang pak & barcode kedua terdeteksi otomatis) → margin per jenis dengan **saran otomatis dari file Anda sendiri**

> Catatan: bila Windows SmartScreen muncul peringatan, klik **More info → Run anyway** (installer belum ditandatangani digital). Data tersimpan lokal di `%APPDATA%\RevData` — uninstall tidak menghapus data Anda. **Upgrade dari v2.7/v2.8: instal saja di atasnya — data aman dan skema otomatis diperbarui.**

## Yang Baru di v2.9.0 — Maximum Polish

### Aplikasi Lebih Ringan, Terasa Lebih Cepat
- Installer turun ke **±114 MB** (dari 127 MB) walau fitur bertambah — paket mati dibuang.
- Splash lebih ramping (±3,3 detik, tetap bisa diklik-lewati) + splash desktop simetris.
- Dashboard memproses data **satu pass** (payload 4 KB); polling identitas tak lagi membawa logo 2 MB.
- Impor Excel kini **transaksional penuh** — gagal di tengah = database tak berubah; file identik tak diimpor ulang; produk manual dilindungi.

### Audit Data Jadi Konsol Perbaikan
- **22 jenis pemeriksaan** (5 baru: margin menggantung, harga jual nol, pemasok tak terdaftar, barcode internal usang, tabrakan barcode kemasan).
- **Tombol perbaikan langsung**: buat barcode internal, terapkan saran harga, daftarkan pemasok, bersihkan data yatim, nolkan stok, uji ulang — per produk atau massal dengan konfirmasi.
- Skor kesehatan kini dihitung dari data penuh — jujur, tidak "terlihat terlalu sehat".

### Laporan Maksimal — 9 Jenis × 4 Format
- Baru: **Temuan Audit, Antrean Label, Pengadaan, Tren Margin Mingguan, Pemasok**.
- Semua bisa **XLSX / Markdown / TXT / PDF**; angka Excel kini **benar-benar numerik** (bisa SUM & sort); periode kustom tanggal; kop toko konsisten di semua format.

### Cetak Tag Harga Lebih Lancar & Jelas
- **Cetak senyap tanpa dialog** ke printer pilihan (aplikasi desktop) + fallback dialog selalu tersedia.
- **Kekuatan tinta Normal/Tebal** untuk printer termal 58 mm; strip uji tetap tersedia.
- Template kustom kini **bisa diedit** langsung; filter **Hanya Barcode-EAN** (dengan pengecualian EC-/PK-) tetap lengkap.

### Semua Fitur Sinkron Satu Sama Lain
- Aksi di satu modul langsung menyegarkan modul lain; mengubah aturan margin otomatis menguji ulang semua harga.
- Penerimaan barang atomik + jejak aktivitas; rename pemasok ikut merapikan produk; draf pesanan otomatis menangkap barang yang baru turun di bawah batas stok.

### UI/UX Dirapikan Total (Neobrutalism Cokelat-Krem)
- Satu sistem tombol/input/kartu di semua modul, terang & malam konsisten, tabel lebar bisa digeser di layar kecil, kontras teks lebih tinggi, sapaan & avatar mengikuti nama toko Anda.

---

**Dikembangkan oleh Fahri Pratama · Balrev Dev** — masukan & laporan bug silakan lewat kontak pribadi.
