# Prototype Warung Annisa (PHP + MySQL)

Fitur: login, data barang, pencatatan stok masuk, penjualan, stok berkurang otomatis, pemisahan pendapatan Jajanan dan Ice Cream, serta rekap harian.

## Menjalankan di komputer dengan XAMPP
1. Install XAMPP, lalu jalankan Apache dan MySQL.
2. Salin folder `warung_annisa` ke `C:\xampp\htdocs\`.
3. Buka `http://localhost/phpmyadmin`, pilih Import, lalu impor `database.sql`.
4. Default config lokal XAMPP: host `localhost`, database `warung_annisa`, username `root`, password kosong.
5. Buka `http://localhost/warung_annisa/setup.php` satu kali untuk membuat akun admin.
6. Hapus `setup.php` setelah berhasil.
7. Buka `http://localhost/warung_annisa/` dan login `admin` / `admin123`.

## Deploy online
Gunakan hosting yang mendukung PHP dan MySQL (Vercel tidak menjalankan PHP biasa secara langsung). Buat database MySQL di panel hosting, impor `database.sql`, unggah isi folder aplikasi ke `public_html`, lalu ubah host/database/user/password di `config.php` sesuai detail hosting. Jalankan `/setup.php` satu kali, hapus file tersebut, lalu akses domain HTTPS.

## Catatan prototype
Satu penyimpanan transaksi mencatat satu jenis produk. Jika nota perlu memuat banyak produk sekaligus, fitur keranjang multi-item dapat ditambahkan. Laporan menggunakan tanggal server. Jangan gunakan data pribadi pelanggan pada demo. Ganti password demo sebelum penggunaan sungguhan.
