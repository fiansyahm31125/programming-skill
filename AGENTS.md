# Panduan Agen

Panduan ini berlaku di seluruh repositori. Setiap perubahan kode wajib menerapkan Clean Code dan SOLID, menilai kebutuhan Design Pattern, serta menjalankan pengujian yang relevan.

## Prinsip implementasi

- Terapkan [Clean Code](Clean%20Code/index.md). Gunakan nama yang menjelaskan maksud, jaga fokus fungsi, ikuti konvensi proyek, dan tangani input serta error secara eksplisit.
- Terapkan [SOLID](SOLID%20Principle/index.md) pada batas tanggung jawab, kontrak, dan dependensi yang terdampak. Jaga kompatibilitas pemanggil ketika menambah atau mengganti implementasi.
- Gunakan [Design Pattern](Design%20Pattern/index.md) jika ada masalah desain konkret yang diselesaikan. Pilih struktur paling sederhana yang menjaga kontrak dan sesuai dengan kode yang sudah ada.
- Batasi perubahan pada cakupan tugas. Pertahankan perilaku publik, validasi, dan keamanan kecuali perubahan tersebut memang diminta.

## Pengujian wajib

- Untuk perbaikan bug atau refaktor, jalankan tes yang relevan sebelum perubahan jika tersedia. Setelah setiap perubahan kode, jalankan tes yang mencakup perilaku dan kontrak terdampak, termasuk kasus regresi atau validasi yang relevan.
- Gunakan suite dan perintah pengujian proyek yang diuji. Jika belum ada tes otomatis yang relevan, verifikasi lewat alur penggunaan yang terdampak. Penambahan unit test memerlukan izin eksplisit pengguna sesuai [panduan Clean Code](Clean%20Code/index.md#6-pengujian-dan-perubahan-aman).
- Jika tes gagal, telusuri penyebabnya. Pertahankan assertion, validasi, dan kontrol keamanan saat memperbaiki kegagalan.
- Untuk perubahan khusus dokumentasi, periksa tautan lokal dan konsistensi isi. Untuk contoh kode yang berubah, uji contoh tersebut jika dapat dijalankan.
- Laporkan perintah atau langkah verifikasi, hasilnya, dan bagian yang belum dapat diverifikasi beserta alasannya.
