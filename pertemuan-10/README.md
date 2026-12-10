# pertemuan-10

1. Nama: Zahra Aulia Febiani    
   NIM: 2522500019

2. Artefak dan kondisi awal berkas P9 milik saya: https://github.com/Zaf019-arch/dpwl-zahra-019/tree/main/pertemuan-09    

3. Hasil pengujian awal (P9): Aplikasi berjalan dengan baik, hanya saja terdapat 1 masalah pada aplikasi saya yaitu gagal mengupload bukti pembayaran DP. Akan tetapi saya sudah mengupdate (mengubah) error tersebut dengan mengganti status verifikasi pembayaran yang sebelumnya "pembayaran_diterima" dan "ditolak" menjadi "valid" dan "invalid" dan ini works properly. Dan sudah melakukan add, commit, dan push ke github.    

4. Mempertahankan ENUM pada status_sewa pada pertemuan-09, dan menambahkan status 'lunas' di pertemuan-10 melalui perintah sql:    
ALTER TABLE `t_sewa` CHANGE `status_sewa`
`status_sewa`
ENUM('diajukan','disetujui','ditolak',
'aktif','selesai','batal','keranjang',
'lunas')
CHARACTER SET utf8mb4 COLLATE
utf8mb4_unicode_520_ci NULL DEFAULT
'keranjang';    

5. Menambahkan beberapa method:    
A. Mengambil daftar transkasi yang membutuhkan syarat pelunasan dengan menggunakan method ***getDaftarPelunasan()*** pada *application\models\Pembayaran_model.php*    
B. Mengambil detail transaksi dan riwayat pembayaran dengan menggunakan method ***getDetailPelunasan(string $kodeSewa)*** pada berkas
*application\models\Pembayaran_model.php*    
C. Menambahkan method internal ***buatKodeBayarPelunasan(string $tanggalKode)*** pada berkas
*application\models\Pembayaran_model.php*    
D. Menambahkan method validasi pelunasan, yaitu ***simpanPelunasan()*** sebelum data pembayaran disimpan.
Tambahkan method *simpanPelunasan(string $kodeSewa, string $metodeBayar, ?string $namaFileBukti =
null)* pada berkas *application\models\Pembayaran_model.php*     

6. Melakukan pengujian akhir aplikasi P10
