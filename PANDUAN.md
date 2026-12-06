# Panduan Belajar Excel dari HP untuk Pemula

Semua contoh fiktif (kedai kopi karangan "Kopi Senja Contoh", es kopi
susu contoh Rp15.000/gelas, data 7 hari). Ganti dengan usaha/angka kalian
sendiri yang benar. Jangan bagikan data pelanggan asli. Nama menu bisa
berbeda menurut versi dan bahasa aplikasi — cari kata kunci fungsinya.

## 1. Apa itu spreadsheet

- Kolom ditandai huruf (A, B, C), baris ditandai angka (1, 2, 3).
- Sel = kotak pertemuan kolom dan baris; alamatnya gabungan huruf+angka,
  misalnya A1, B3, C8. Rumus menyebut sel dari alamatnya.
- Isi berubah → total/rata-rata/grafik ikut berubah sendiri.
- Dari HP bisa: tabel jangan terlalu lebar, cubit layar untuk zoom.

## 2. Google Sheets gratis dari HP

- Gratis untuk pemakaian pribadi dasar dengan akun Google (akun
  Gmail/YouTube yang sama bisa dipakai).
- Aplikasi Google Sheets dari toko aplikasi resmi, atau
  sheets.google.com dari browser HP. File sama di akun kalian.
- Buat spreadsheet kosong baru, segera beri nama jelas,
  mis. `Rekap Penjualan Desember`.
- Simpan otomatis selama ada internet; offline terbatas — siapkan file
  sebelum berangkat ke tempat tanpa sinyal.
- Excel mobile: dasar gratis, sebagian fitur butuh Microsoft 365.
  Rumus dasarnya sama di kedua aplikasi.
- Jaga akun Google: kata sandi kuat + verifikasi dua langkah.

## 3. Input data rapi

- Baris 1 = judul kolom: A `Tanggal`, B `Gelas Terjual`, C `Pendapatan`.
- Data baris 2–8 (Senin–Minggu), contoh fiktif:

  | Tanggal | Gelas Terjual | Pendapatan |
  |---|---|---|
  | 2026-12-01 | 42 | 630000 |
  | 2026-12-02 | 38 | 570000 |
  | 2026-12-03 | 45 | 675000 |
  | 2026-12-04 | 50 | 750000 |
  | 2026-12-05 | 67 | 1005000 |
  | 2026-12-06 | 72 | 1080000 |
  | 2026-12-07 | 58 | 870000 |

- Angka diketik polos: `630000`, tanpa titik pemisah ribuan dan tanpa
  tulisan Rp. Tampilan Rupiah diatur lewat format (langkah 6).
- Angka yang benar rata kanan; teks rata kiri. Angka rata kiri =
  terbaca teks, tidak bisa dijumlahkan — periksa sejak awal.
- Satu baris satu hari; jangan ada baris kosong di tengah data.
  Hari libur tetap ditulis dengan angka 0.

## 4. Rumus dasar (hitung manual dulu, lalu buktikan)

Semua rumus diawali tanda `=`. Rentang `B2:B8` = sel B2 sampai B8.

| Rumus | Hasil contoh | Arti |
|---|---|---|
| `=SUM(B2:B8)` | 372 | total gelas terjual |
| `=SUM(C2:C8)` | 5580000 | total pendapatan (Rp5.580.000) |
| `=AVERAGE(B2:B8)` | ≈ 53,14 | rata-rata gelas per hari |
| `=AVERAGE(C2:C8)` | ≈ 797143 | rata-rata pendapatan per hari |
| `=MAX(B2:B8)` | 72 | terbesar (Sabtu) |
| `=MIN(B2:B8)` | 38 | terkecil (Selasa) |
| `=COUNT(B2:B8)` | 7 | jumlah hari tercatat |

Hasil rumus harus sama dengan hitungan manual. Beda? Periksa rentangnya.

## 5. Rumus IF + salin rumus

Target harian 50 gelas, kolom D judulnya `Keterangan Target`:

```
=IF(B2>=50;"Target tercapai";"Belum tercapai")
```

- Bacanya: jika B2 mencapai 50 atau lebih → "Target tercapai",
  kalau tidak → "Belum tercapai".
- Jawaban teks diapit tanda kutip. Pemisah antar bagian bisa `;` atau
  `,` tergantung pengaturan bahasa aplikasi; kalau ditolak, coba satunya.
- Ketik sekali di D2, lalu salin ke D3:D8. Alamat sel menyesuaikan
  barisnya sendiri (referensi relatif).
- Hasil contoh: Kamis, Jumat, Sabtu, Minggu "Target tercapai" (4 hari).
- Periksa salinan pertama: ketuk sel, lihat rumusnya di bilah rumus.
- Pola sama untuk stok: `=IF(B2<10;"Segera pesan";"Aman")`.

## 6. Rapikan tampilan

- Format mata uang Rupiah untuk kolom pendapatan: 630000 tampil
  Rp630.000, isi tetap angka, rumus tetap bekerja.
- Judul kolom dibuat tebal; warna latar secukupnya.
- Lebar kolom pas supaya angka tidak terpotong/tanda pagar.
- Bekukan (freeze) baris judul supaya tetap terlihat saat menggulir.
- Urutkan (sort): pastikan seluruh baris ikut berpindah, jangan satu
  kolom saja — data bisa kacau. Salah urut? Segera undo.
- Filter menyembunyikan baris sementara, bukan menghapus.

## 7. Grafik sederhana

- Pilih A1:B8 (termasuk judul) → Sisipkan → Grafik → batang.
- Judul jelas, mis. `Gelas Terjual per Hari`; label hari terbaca.
- Baca polanya: Selasa tersepi (38), Sabtu puncak (72) — akhir pekan
  ramai. Keputusan: stok ekstra Jumat–Sabtu, promo di Selasa.
- Sumbu tegak mulai dari nol supaya tinggi batang jujur.
- Grafik mengikuti data; angka diubah, batang ikut berubah.

## 8. Simpan, bagikan, ekspor

- Simpan otomatis (ada internet) + nama file jelas; salinan cadangan
  berkala, mis. di akhir bulan.
- Izin berbagi: lihat / komentar / edit. Izin edit hanya untuk orang
  yang dipercaya dan memang perlu mengubah data.
- Tautan berbagi perlakukan seperti kunci rumah. Jangan bagikan data
  pelanggan asli (nama, nomor HP, alamat, utang per orang).
- Ekspor: Excel `.xlsx` (rumus ikut, bisa diedit), PDF (laporan
  terkunci), CSV (data mentah). Setelah ekspor, buka dan periksa.

## 9. Kesalahan umum + latihan

- **Angka jadi teks**: rata kiri, tidak terjumlah. Ketik ulang polos,
  pakai format Rupiah untuk tampilan.
- **Koma vs titik desimal**: Indonesia 53,14; pengaturan Inggris memakai
  titik. Sesuaikan dengan pengaturan bahasa/wilayah spreadsheet.
- **#VALUE!** rumus menghitung teks; **#REF!** sel tujuan terhapus;
  **#NAME?** nama rumus salah ketik. Ketuk sel, baca rumusnya, betulkan.
- **Nama file berantakan**: sebut isi + periode sejak awal.
- **Urutkan satu kolom saja**: segera undo, ulangi seluruh baris.
- **Izin edit untuk semua orang**: periksa + turunkan yang tak perlu.

Latihan lanjutan: (1) rekap penjualan sendiri 7 hari dengan pola sama;
(2) daftar pengeluaran seminggu + total + terbesar; (3) daftar stok
dengan IF pengingat pesan ulang.
