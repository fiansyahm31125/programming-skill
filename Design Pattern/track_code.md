# Pelacakan Design Pattern di Insomnia

Tanggal pemeriksaan: 12 November 2026  
Panduan: [index.md](index.md)

## Cakupan

Ini **inventaris awal, belum daftar lengkap seluruh proyek**. Kode yang diperiksa berpusat pada `api-icha-bot-ai-new`, `service-icha-new`, dan `fe-insomnia`. Penilaian didasarkan pada pembacaan kode, bukan verifikasi end-to-end. Istilah **serupa/sebagian** berarti mekanisme yang ditemukan tidak cukup untuk mengklaim seluruh struktur pola formal.

Path relatif berikut dihitung dari folder `Code Principle/Design Pattern`; nomor baris dapat berubah.

## Pembuatan objek

### Factory — fungsi pembuat; bukan Factory Method GoF yang dipastikan

- [`make_chat_llm` dan `make_vision_llm`](../../api-icha-bot-ai-new/src/apps/app1/controllers/llm_factory.py): membuat `ChatOpenAI` dengan konfigurasi model masing-masing dan meneruskan kwargs.
- **Bukti/batas:** konstruksi dipusatkan dalam fungsi. Tidak ditemukan bukti pada bagian ini tentang hierarki creator dan factory method yang dioverride subclass.

### Shared instance — serupa Singleton pada satu proses

- [`get_engine`, `dispose_engine`](../../api-icha-bot-ai-new/src/apps/app1/database/engine.py): engine dibuat secara lazy, disimpan pada variabel modul, dan dilindungi lock; `dispose_engine` melepaskannya.
- **Batas:** instance berlaku per proses dan dapat dibuat kembali setelah dispose; bukan jaminan hanya satu engine untuk seluruh deployment atau singleton GoF formal.

## Akses data dan integrasi

### Repository — penerapan parsial berbasis fungsi

- [`get_message_rows`, `get_history_rows`](../../api-icha-bot-ai-new/src/apps/app1/database/repositories/conversation.py): membungkus query SQLAlchemy untuk pesan dan riwayat.
- [`get_static_rows`, `get_bot_ids`](../../api-icha-bot-ai-new/src/apps/app1/database/repositories/knowledge.py): memusatkan query data knowledge dan bot.
- [`get_bot_profile`](../../api-icha-bot-ai-new/src/apps/app1/database/legacy/repositories/bot.py): akses data bot pada jalur database legacy.
- **Batas:** beberapa fungsi mengembalikan baris/tuple dan belum tentu menyediakan antarmuka koleksi domain seperti definisi Repository formal.

### Unit of Work — transaksi

- [`session_scope`](../../api-icha-bot-ai-new/src/apps/app1/database/session.py): membuat SQLAlchemy Session dan `session.begin()` untuk satu konteks transaksi.
- [`cursor_scope`](../../api-icha-bot-ai-new/src/apps/app1/database/legacy/session.py): mengelola cursor, commit/rollback untuk operasi tulis, dan penutupan koneksi legacy.
- **Batas:** konteks transaksi ini mengoordinasikan unit kerja; rincian pelacakan objek bergantung pada SQLAlchemy dan fungsi masing-masing.

### Gateway — API bot

- [`postToBot`](../../service-icha-new/src/libs/icha_bot.js): memusatkan URL, header, request POST, dan pembacaan body respons API bot.
- Pemakai yang dapat diperiksa: [`postClassification`](../../service-icha-new/src/libs/customer-insight-classifier.js) dan controller [`customer-insight-analysis.controller.js`](../../service-icha-new/src/controllers/api/insight/customer-insight-analysis.controller.js).
- **Batas:** helper ini gateway HTTP sederhana, bukan Adapter GoF secara otomatis.

## Perilaku dan ketahanan

### Observer — subscription state

- [`useAuthStore.subscribe`](../../fe-insomnia/src/lib/stores/customerInsightStore.js): mendengarkan perubahan state autentikasi untuk menyesuaikan state Customer Insight dan melanjutkan analisis.
- **Batas:** ini mekanisme subscription dari Zustand; perilaku lintas browser tetap memerlukan mekanisme pemulihan terpisah.

### Retry dengan backoff

- [`postClassification`](../../service-icha-new/src/libs/customer-insight-classifier.js): mengulang status HTTP tertentu dengan batas percobaan, `Retry-After`, atau jeda eksponensial.
- **Batas:** ini retry, bukan circuit breaker. Periksa idempotensi dan perilaku upstream sebelum menerapkan ulang pada operasi lain.

### Dependency Injection — teknik pendukung

- [`read_image_context`](../../api-icha-bot-ai-new/src/apps/app2/controllers/image_reader.py): menerima `llm` opsional; jika tidak diberikan, membuat model default.
- [`session_scope`](../../api-icha-bot-ai-new/src/apps/app1/database/session.py): menerima `engine` opsional dan memakai engine default bila tidak diberikan.
- [`classifyCustomerBubbles`](../../service-icha-new/src/libs/customer-insight-classifier.js): menerima `db` melalui opsi dengan default Prisma.
- **Batas:** parameter yang dapat diganti memudahkan isolasi, tetapi tidak otomatis membuktikan DIP atau semua implementasi kompatibel.

## Pola yang belum diverifikasi

Belum ada bukti yang cukup dalam cakupan pemeriksaan ini untuk mengklaim Abstract Factory, Builder, Prototype, Bridge, Composite, Decorator GoF, Facade GoF, Flyweight, Proxy GoF, Chain of Responsibility GoF, Command, Mediator, Memento, State GoF, Strategy GoF, Template Method, Visitor, Interpreter, Circuit Breaker, atau Cache-aside. Status ini **bukan pernyataan bahwa pola tersebut tidak ada** di seluruh proyek.

## Langkah audit lanjutan

- Telusuri setiap modul produksi dan pemakainya, tanpa memasukkan dependensi atau build output sebagai implementasi proyek.
- Catat nama fungsi/kelas, lokasi, pemanggil, bukti peran dalam pola, dan batas penerapannya.
- Periksa tes kontrak dan perilaku runtime sebelum menyatakan implementasi lengkap atau dapat saling menggantikan.
