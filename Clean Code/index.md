# Clean Code

Clean Code adalah pendekatan menulis kode yang mudah dibaca, dipahami, diuji, dan diubah oleh pengembang berikutnya. Terapkan aturan berikut sesuai konteks dan konvensi proyek; kode yang singkat belum tentu lebih jelas.

## 1. Nama yang jelas

- Gunakan nama yang menjelaskan tujuan variabel, fungsi, kelas, dan modul.
- Hindari singkatan yang tidak umum dan nama umum seperti `data` jika konteksnya tidak jelas.
- Gunakan istilah bisnis secara konsisten dan hindari menamai sesuatu dengan perilaku yang tidak dilakukannya.

## 2. Fungsi dan tanggung jawab

- Usahakan setiap fungsi memiliki tujuan yang jelas dan tingkat abstraksi yang konsisten.
- Pisahkan validasi, logika bisnis, akses data, dan komunikasi eksternal bila pemisahan membantu pemahaman.
- Hindari fungsi dengan banyak percabangan atau parameter yang tidak berkaitan, tetapi jangan membuat helper hanya untuk memendekkan baris.
- Buat efek samping, termasuk perubahan state dan panggilan layanan, mudah dikenali.

## 3. Struktur dan konsistensi

- Ikuti struktur, indentasi, penamaan, dan pola error pada area kode yang diubah.
- Kelompokkan kode yang berkaitan dan hapus duplikasi jika memang memiliki aturan dan alasan perubahan yang sama.
- Hindari abstraksi prematur, pemformatan ulang yang tidak terkait, dan perubahan di luar kebutuhan.

## 4. Validasi dan penanganan error

- Validasi input pada batas sistem: field wajib, format, rentang, ukuran, tipe file, dan hak akses sesuai kontrak.
- Berikan pesan error yang jelas dan pertahankan status serta bentuk respons yang disepakati.
- Jangan menyembunyikan kegagalan; catat penyebab dan konteks yang relevan tanpa menuliskan kredensial atau data sensitif.
- Tutup file, koneksi, dan resource lainnya pada jalur berhasil maupun gagal.

## 5. Komentar dan dokumentasi

- Utamakan kode dan nama yang menjelaskan maksudnya; tambahkan komentar untuk alasan atau batasan yang tidak jelas dari kode.
- Jaga komentar tetap singkat dan sesuai perilaku aktual. Hapus komentar yang usang saat mengubah kode terkait.
- Catat perubahan kontrak dan arsitektur pada dokumentasi proyek yang relevan.

## 6. Pengujian dan perubahan aman

- Gunakan tes untuk memeriksa perilaku, kontrak, validasi, dan regresi yang relevan, bukan sekadar meniru detail implementasi.
- Jalankan tes yang tersedia setelah perubahan kode dan laporkan hasil serta keterbatasannya.
- Ikuti `AGENTS.md` proyek: penambahan unit test memerlukan izin eksplisit pengguna.
- Jangan melemahkan validasi, keamanan, atau assertion hanya agar refaktor terlihat lebih rapi.

## 7. Keterkaitan dengan prinsip lain

- [SOLID Principle](../SOLID%20Principle/index.md) membantu menilai tanggung jawab dan ketergantungan komponen.
- [Design Pattern](../Design%20Pattern/index.md) menyediakan pola untuk masalah desain yang berulang.
- Keduanya adalah alat bantu, bukan kewajiban menambah kelas atau abstraksi.

Lihat [track_code.md](track_code.md) untuk contoh yang telah diperiksa di Insomnia.
