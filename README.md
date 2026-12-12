# PasarTani MVP

Versi awal aplikasi marketplace hasil panen. Bisa dibuka sebagai website dan dipasang ke layar utama Android sebagai PWA.

## Cara menjalankan
1. Ekstrak ZIP.
2. Buka `index.html` di browser untuk mencoba fitur dasar.
3. Untuk fitur instalasi PWA/offline, unggah seluruh isi folder ke hosting HTTPS.

## Hosting gratis
Pilihan mudah: GitHub Pages.
1. Buat akun GitHub dan repository publik baru bernama `pasartani`.
2. Unggah `index.html`, `manifest.json`, `sw.js`, dan `icon.svg` ke folder utama repository.
3. Buka Settings > Pages.
4. Pada Build and deployment pilih Deploy from a branch, pilih `main` dan `/ (root)`, lalu Save.
5. Tunggu alamat website GitHub Pages muncul. Buka alamat itu di Android Chrome.
6. Pilih menu Chrome (⋮) > Install app atau Tambahkan ke layar utama.

## Penting: batas versi awal
- Data produk dan pesanan tersimpan di browser/perangkat yang digunakan (localStorage). Jadi data belum tersinkron ke seluruh pengguna nasional.
- Ada 3 produk contoh. Hapus/ganti produk contoh sebelum dipakai sungguhan.
- Tombol pesan mencatat pesanan lokal dan membuka WhatsApp penjual.
- Pilihan TUNAI dan TRANSFER hanya mencatat metode yang disepakati. Aplikasi belum menerima, menahan, atau memverifikasi uang.
- Jangan mengirim uang sebelum memverifikasi identitas penjual, barang, ongkir, dan kesepakatan.

## Agar menjadi marketplace nasional sungguhan
Perlu backend/database online dan autentikasi, misalnya Supabase paket gratis. Tahap integrasi berikutnya:
1. Buat proyek Supabase.
2. Buat tabel `profiles`, `products`, `orders` dan aturan Row Level Security (RLS).
3. Hubungkan aplikasi dengan Supabase URL dan anon key.
4. Tambahkan autentikasi petani/pembeli, unggah foto, sinkronisasi stok, dan status pesanan.
5. Untuk pembayaran dalam aplikasi, daftar ke penyedia payment gateway resmi. Akun merchant, verifikasi, dan biaya transaksi mungkin diperlukan. Jangan menyimpan nomor kartu atau PIN di aplikasi.

## Fitur yang sudah tersedia
- Daftar dan pencarian produk serta filter kategori.
- Formulir penjual: harga, satuan, stok, lokasi, WhatsApp, catatan.
- Pemesanan dan pilihan metode tunai/transfer.
- Kontak WhatsApp penjual.
- Riwayat pesanan lokal.
- Ekspor cadangan JSON.
- Dukungan PWA dan cache dasar.
