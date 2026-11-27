# Design Pattern

Design pattern adalah pola solusi yang dapat digunakan kembali untuk masalah desain yang berulang. Pola menjelaskan hubungan dan tanggung jawab antarkomponen, bukan kode yang harus disalin apa adanya. Pilih berdasarkan masalah nyata dan pertimbangkan kompleksitasnya. Prinsip desain terkait: [SOLID Principle](../SOLID%20Principle/index.md). Contoh di Insomnia: [track_code.md](track_code.md).

## Referensi dan batasannya

- [Design Pattern — Dicoding](https://www.dicoding.com/blog/design-pattern/): referensi yang diminta. Pada pemeriksaan 12 November 2026 halaman mengembalikan HTTP 405 kepada alat penelusuran, sehingga isinya belum dapat dibandingkan dan tidak dapat dipastikan pola mana yang sudah atau belum tercakup di sana.
- [Catalog of Design Patterns — Refactoring.Guru](https://refactoring.guru/design-patterns/catalog): daftar 23 pola GoF dan pengelompokannya.
- [Patterns of Enterprise Application Architecture — Martin Fowler](https://martinfowler.com/eaaCatalog/): pola aplikasi enterprise, termasuk Repository, Unit of Work, dan Gateway.

Katalog di bawah melengkapi referensi tersebut; daftar tambahan tidak diklaim sebagai daftar yang pasti tidak ada di artikel Dicoding.

## Creational — cara membuat objek

1. **Factory Method**: delegasikan pemilihan produk ke metode pembuatan yang dapat divariasikan. Gunakan saat pemakai memerlukan kontrak produk tanpa menentukan kelas konkretnya; pemakaian fungsi pembuat biasa belum tentu Factory Method GoF.
2. **Abstract Factory**: buat keluarga objek yang saling cocok melalui satu antarmuka tanpa memilih kelas konkret pada pemakai.
3. **Builder**: susun objek kompleks bertahap, memisahkan proses penyusunan dari representasi akhirnya.
4. **Prototype**: buat objek baru dengan menyalin objek yang sudah ada, tanpa bergantung pada kelas konkretnya.
5. **Singleton**: batasi sebuah kelas pada satu instance dan sediakan titik akses; pertimbangkan state global, konkurensi, pengujian, dan batas proses.

## Structural — cara menyusun objek

1. **Adapter**: terjemahkan antarmuka komponen agar dapat digunakan oleh pemakai dengan kontrak berbeda.
2. **Bridge**: pisahkan abstraksi dari implementasinya agar keduanya dapat berubah secara independen.
3. **Composite**: susun objek tunggal dan kelompok sebagai struktur pohon dengan cara pemakaian yang seragam.
4. **Decorator**: bungkus objek untuk menambah perilaku sambil mempertahankan antarmuka dasarnya; decorator bahasa Python tidak otomatis merupakan pola GoF ini.
5. **Facade**: sediakan antarmuka sederhana untuk mengoordinasikan subsistem yang lebih rumit.
6. **Flyweight**: bagikan state intrinsik yang sama antarobjek untuk mengurangi penggunaan memori.
7. **Proxy**: wakili objek lain untuk mengendalikan akses, misalnya melalui lazy loading, kontrol akses, atau cache.

## Behavioral — komunikasi dan tanggung jawab

1. **Chain of Responsibility**: teruskan permintaan melalui rangkaian handler hingga ditangani atau rangkaian selesai.
2. **Command**: bungkus permintaan sebagai objek agar dapat dijadwalkan, diantrekan, atau dicatat.
3. **Iterator**: sediakan cara mengakses elemen koleksi secara berurutan tanpa membuka detail struktur internal.
4. **Mediator**: pusatkan koordinasi antarkomponen agar tidak saling bergantung secara langsung.
5. **Memento**: simpan dan pulihkan snapshot state tanpa membuka detail internal secara berlebihan.
6. **Observer**: beri tahu subscriber ketika state atau kejadian pada subject berubah.
7. **State**: ubah perilaku objek berdasarkan state internal yang dimodelkan terpisah.
8. **Strategy**: tukar algoritma melalui kontrak yang sama tanpa mengubah pemanggil.
9. **Template Method**: definisikan kerangka algoritma dan delegasikan langkah tertentu ke implementasi turunan.
10. **Visitor**: tambahkan operasi pada struktur objek dengan memisahkan operasi dari kelas elemennya.
11. **Interpreter**: representasikan dan evaluasi aturan atau ekspresi suatu bahasa sederhana.

## Pola aplikasi enterprise dan ketahanan

- **Repository**: pusatkan akses koleksi objek/domain di balik operasi penyimpanan; modul query yang dinamai repository bisa merupakan penerapan parsial.
- **Unit of Work**: koordinasikan perubahan yang termasuk satu unit transaksi, termasuk commit dan rollback.
- **Gateway**: bungkus komunikasi dengan sistem eksternal di belakang operasi yang digunakan aplikasi.
- **Data Transfer Object (DTO)**: bawa data antarproses atau lapisan melalui struktur yang jelas.
- **Service Layer**: koordinasikan operasi aplikasi dan aturan yang dibutuhkan oleh pemanggil.
- **Retry dengan backoff**: ulangi kegagalan sementara dengan batas percobaan dan jeda; perhatikan idempotensi dan jangan ulangi seluruh error secara membabi buta.
- **Circuit Breaker**: hentikan sementara panggilan ke dependensi yang berulang kali gagal, lalu uji pemulihan secara terkendali. Ini berbeda dari retry.
- **Cache-aside**: aplikasi memeriksa cache dahulu, mengambil dari sumber saat miss, lalu memperbarui cache; rancang invalidasi dan isolasi data.
- **Dependency Injection**: sediakan dependensi dari luar untuk mengurangi keterikatan dan memudahkan pengujian. Ini teknik desain, bukan satu dari 23 pola GoF.

## Cara menilai penerapan

1. Temukan masalah yang diselesaikan, peran objek/fungsi, pemanggil, dan batas kontraknya.
2. Bandingkan struktur serta perilaku aktual dengan pola; nama file atau fungsi saja bukan bukti.
3. Catat apakah implementasi cocok, serupa sebagian, atau belum terverifikasi.
4. Periksa batas proses, transaksi, keamanan, dan pengujian sebelum menyarankan perubahan.
5. Hindari menerapkan pola hanya untuk menambah lapisan atau istilah.
