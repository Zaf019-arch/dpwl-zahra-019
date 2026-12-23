# pertemuan-12

# P12 - Penyelesaian atau Pengembalian Objek Transaksi dengan MVC

## Berkas baru
- application/models/Pengembalian_model.php
- application/controllers/Pengembalian_controller.php
- application/views/admin/pengembalian.php
- application/views/admin/pengembalian_detail.php

## Berkas diubah
- application/config/routes.php: tiga route P12.
- application/views/templates/sidebar.php: menu Pengembalian Kendaraan.
- application/models/Pembayaran_model.php: perbaikan galat (di bawah).
- application/views/admin/pelunasan_detail.php: menerima status aktif.

## Galat yang ditemukan dan perbaikannya
1. Verifikasi DP tidak mengubah status transaksi (tetap diajukan), sehingga serah terima dan pelunasan ditolak. Kini status menjadi disetujui dan kendaraan menjadi disewa.
2. Transaksi yang sudah diserahterimakan (aktif) tidak bisa dilunasi. Kini pelunasan menerima status aktif.

## Urutan proses
Verifikasi DP -> Serah Terima -> Pelunasan -> Pengembalian.
Jika pelunasan dilakukan sebelum serah terima, status menjadi lunas dan serah terima tidak dapat dilakukan.

## SQL yang dijalankan di phpMyAdmin
```sql
ALTER TABLE t_kembali
MODIFY COLUMN stts_blk ENUM('normal','terlambat','rusak')
COLLATE utf8mb4_unicode_520_ci NOT NULL DEFAULT 'normal';
```

Hanya jika ada data lama yang DP-nya valid tetapi masih diajukan (cadangkan basis data dulu):
```sql
UPDATE t_sewa s
INNER JOIN t_bayar b ON b.kode_sewa = s.kode_sewa AND b.jns_byr = 'dp' AND b.sttus_byr = 'valid'
SET s.status_sewa = 'disetujui'
WHERE s.status_sewa = 'diajukan';

UPDATE t_mobil m
INNER JOIN t_pilih p ON p.no_plat = m.no_plat
INNER JOIN t_sewa s ON s.kode_sewa = p.kode_sewa
SET m.status_unit = 'disewa'
WHERE s.status_sewa = 'disetujui';
```

## Hasil pengujian (basis data tiruan, PHP 8.3, MariaDB, tanpa peramban)
| No | Skenario | Hasil |
|---|---|---|
| 1 | Daftar transaksi siap dikembalikan | Berhasil |
| 2 | Detail dan seluruh kendaraan | Berhasil |
| 3 | Pengembalian normal | selesai, tersedia |
| 4 | Pengembalian terlambat | lunas, tersedia |
| 5 | Pengembalian rusak | selesai, tidaktersedia |
| 6 | Transaksi belum lunas | Ditolak |
| 7 | Pelunasan tidak valid / bukan milik transaksi | Ditolak |
| 8 | Pelunasan sudah digunakan | Ditolak |
| 9 | Transaksi tanpa kendaraan | Ditolak |
| 10 | Keterangan kosong | Ditolak |
| 11 | Keterangan lebih dari 255 karakter | Ditolak |
| 12 | Kegagalan penyimpanan | Rollback berhasil |

Catatan: pada skenario 6, pelunasan berstatus pending, dan pengiriman ulang, data tidak berubah tetapi halaman detail menampilkan 404. Pesan galatnya baru muncul di halaman daftar pengembalian (perilaku kode modul).

Uji ulang di Laragon dengan basis data Anda sebelum menyalin hasil ini sebagai hasil pengujian Anda.
