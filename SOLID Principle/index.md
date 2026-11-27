# SOLID Principle

SOLID adalah lima prinsip desain perangkat lunak untuk membantu kode lebih mudah dipahami, diuji, dan dikembangkan. Terapkan sesuai kebutuhan; hindari membuat abstraksi yang tidak diperlukan.

## S — Single Responsibility Principle (SRP)

Sebuah modul, kelas, atau fungsi sebaiknya memiliki satu tanggung jawab utama dan satu alasan utama untuk berubah.

- Pisahkan validasi input, logika bisnis, dan akses data jika masing-masing memiliki tanggung jawab yang berbeda.
- Beri nama fungsi sesuai pekerjaan yang dilakukannya.
- Jangan memecah fungsi hanya agar lebih pendek jika hasilnya justru lebih sulit dipahami.

## O — Open/Closed Principle (OCP)

Kode sebaiknya terbuka untuk pengembangan, tetapi tertutup terhadap perubahan pada perilaku yang sudah stabil.

- Tambahkan perilaku baru melalui titik ekstensi yang sesuai, seperti fungsi, strategi, atau implementasi yang sudah tersedia.
- Pertahankan kontrak yang digunakan oleh pemanggil lama.
- Buat titik ekstensi ketika variasi kebutuhan memang ada; jangan menambahkan abstraksi hanya untuk kemungkinan yang belum jelas.

## L — Liskov Substitution Principle (LSP)

Implementasi turunan atau pengganti harus dapat digunakan melalui kontrak induknya tanpa merusak perilaku yang diharapkan pemanggil.

- Penuhi input, output, efek samping, dan penanganan error yang dijanjikan kontrak.
- Jangan memperketat syarat input atau melemahkan jaminan hasil secara tidak terduga.
- Jika implementasi tidak dapat memenuhi kontrak, gunakan kontrak yang lebih tepat.

## I — Interface Segregation Principle (ISP)

Pemakai tidak seharusnya bergantung pada operasi yang tidak mereka perlukan.

- Rancang interface atau kontrak yang kecil dan sesuai kebutuhan pemakainya.
- Pisahkan operasi yang tidak selalu digunakan bersama.
- Hindari memaksa implementasi menyediakan metode kosong atau tidak relevan.

## D — Dependency Inversion Principle (DIP)

Logika tingkat tinggi sebaiknya bergantung pada kontrak yang stabil, bukan pada detail implementasi tingkat rendah secara langsung.

- Gunakan interface atau fungsi yang jelas sebagai batas antara logika bisnis dan layanan eksternal.
- Sediakan dependensi melalui parameter atau mekanisme yang sudah digunakan proyek ketika diperlukan untuk penggantian atau pengujian.
- Hindari membuat lapisan tambahan jika tidak memberikan manfaat yang nyata.

## Penerapan dalam pekerjaan sehari-hari

1. Pahami alur dan kontrak kode yang sudah ada sebelum melakukan perubahan.
2. Pilih prinsip yang menyelesaikan masalah nyata, bukan sekadar mengejar kesesuaian istilah.
3. Jaga perubahan tetap fokus dan konsisten dengan pola di sekitar kode.
4. Jalankan pengujian yang relevan dan periksa dampak pada pemakai lain.
