# Noble Library

[![Deploy](https://img.shields.io/badge/Deploy-GitHub%20Pages-blue?style=for-the-badge)](https://heldariani.github.io/tugas-dwsp-heldariani/index.html)

Proyek ini adalah katalog digital sederhana untuk buku. Menggunakan `HTML`, `CSS`, dan `JavaScript` tanpa dependensi eksternal lain selain Google Fonts.

## Fitur

- Halaman utama `index.html` dengan daftar buku interaktif
- Fitur pencarian untuk menemukan buku berdasarkan judul, penulis, atau kategori
- Formulir penambahan buku baru yang muncul ketika tombol "Tambah Buku" diklik
- Penyimpanan data buku di `localStorage` sehingga daftar buku dapat dipertahankan di browser
- Halaman detail `detail.html` untuk menampilkan informasi lengkap buku yang dipilih
- Tampilan responsif untuk desktop dan perangkat mobile

## Struktur Proyek

- `index.html` — halaman utama katalog buku
- `detail.html` — halaman detail untuk melihat informasi buku terpilih

## Cara Menjalankan

1. Buka folder proyek di browser.
2. Buka `index.html`.
3. Cari buku menggunakan kolom pencarian.
4. Klik judul buku untuk melihat halaman detail.
5. Klik tombol `Tambah Buku` untuk menambahkan entri baru.

## Cara Menambahkan Buku

1. Klik tombol `Tambah Buku`.
2. Isi semua kolom pada formulir.
3. Klik tombol `Tambah Buku` di bawah formulir.
4. Buku baru akan muncul di daftar dan disimpan ke `localStorage`.

## Catatan

- Data buku baru disimpan secara lokal di browser pengguna.
- Jika `localStorage` dihapus atau digunakan dalam mode penyamaran yang dibatasi, data tidak akan tersimpan.
- Halaman detail memilih buku berdasarkan parameter `id` di URL, misalnya `detail.html?id=1`.

## Lisensi

Proyek ini dibuat untuk tugas dan demonstrasi. Bebas digunakan dan dikembangkan lebih lanjut.
