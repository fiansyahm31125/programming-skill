# Pelacakan SOLID pada kode Insomnia

Tanggal pemeriksaan: 12 November 2026  
Prinsip: [index.md](index.md)

## Cakupan dan cara membaca

Dokumen ini merupakan **inventaris awal yang belum lengkap**, bukan klaim bahwa seluruh fungsi di proyek sudah diperiksa atau sepenuhnya memenuhi SOLID. Pemeriksaan statis difokuskan pada `api-icha-bot-ai-new`, `service-icha-new`, dan `fe-insomnia`, terutama App1/App2, Customer Insight, knowledge, dan helper terkait. Folder cadangan, dependensi, output build, dan proyek riset tidak diaudit.

SOLID berlaku pada desain dan hubungan antarkomponen. Fungsi yang kecil atau dapat dipakai ulang tidak otomatis membuktikan OCP, LSP, ISP, atau DIP. Kategori di bawah menjelaskan bukti yang terlihat, bukan sertifikasi kualitas fungsi secara menyeluruh. Nomor baris adalah posisi saat pemeriksaan dan dapat berubah.

## S — Single Responsibility Principle

### AI Bot Icha

- `_validate_message` — `api-icha-bot-ai-new/src/apps/app2/controllers/message_input.py:25`: mengubah dan memvalidasi payload menjadi model pesan; validasi Pydantic dipetakan ke error request.
- `_bounded_form` — `api-icha-bot-ai-new/src/apps/app2/controllers/message_input.py:33`: mengelola parsing dan batas ukuran form multipart, termasuk penutupan resource.
- `_get_message_type` — `api-icha-bot-ai-new/src/apps/app2/controllers/message_input.py:79`: menentukan jenis pesan dari form dan file.
- `_handle_json_message` — `api-icha-bot-ai-new/src/apps/app2/controllers/message_input.py:70`: menangani input JSON sebelum meneruskan pesan ke fungsi chat.
- `_handle_excel_message`, `_handle_image_message`, `_handle_pdf_message` — `api-icha-bot-ai-new/src/apps/app2/controllers/message_input.py:95`, `:126`, `:145`: masing-masing menangani validasi dan pemrosesan jenis file terkait. Fungsi-fungsi ini masih menggabungkan beberapa langkah dalam alur masing-masing; bukan berarti SRP sempurna.
- `read_excel_context` — `api-icha-bot-ai-new/src/apps/app2/controllers/excel_reader.py:22`: memvalidasi dan membaca Excel untuk menghasilkan konteks.
- `prepare_image_base64` — `api-icha-bot-ai-new/src/apps/app2/controllers/image_reader.py:39`: menyiapkan representasi gambar untuk pemrosesan lebih lanjut.
- `read_pdf_context` — `api-icha-bot-ai-new/src/apps/app2/controllers/pdf_reader.py:17`: membaca PDF menjadi konteks.
- `get_data_chatbot` — `api-icha-bot-ai-new/src/apps/app1/database/repositories/bot.py:6`: mengambil data chatbot melalui repository.
- `get_message_rows`, `get_history_rows` — `api-icha-bot-ai-new/src/apps/app1/database/repositories/conversation.py:28`, `:37`: memisahkan pengambilan pesan dan riwayat dari controller.
- `get_static_rows` — `api-icha-bot-ai-new/src/apps/app1/database/repositories/knowledge.py:12`: mengambil knowledge static sesuai bot dan jenisnya.
- `build_tone_of_voice` — `api-icha-bot-ai-new/src/apps/app1/controllers/v2/message_bot.py:186`: membangun instruksi nada bicara.
- `build_knowledge_answer_prompt` — `api-icha-bot-ai-new/src/apps/app1/controllers/v2/message_bot.py:223`: menyusun prompt jawaban berbasis knowledge.
- `_filter_docs_with_scores` — `api-icha-bot-ai-new/src/apps/app1/controllers/v2/message_bot.py:71`: mengolah dokumen beserta skor berdasarkan threshold dan mode audit.

### Backend Service Icha

- `botHeaders` — `service-icha-new/src/libs/icha_bot.js:6`: membentuk header untuk API bot.
- `postToBot` — `service-icha-new/src/libs/icha_bot.js:11`: memusatkan request POST ke API bot dan mengembalikan body respons; helper tetap memiliki beberapa tugas teknis terkait request.
- `validateKnowledgeFile` — `service-icha-new/src/libs/knowledge-upload.js:15`: memvalidasi tipe dan isi file knowledge.
- `extractKnowledgeDocument` — `service-icha-new/src/libs/knowledge-document.js:17`: mengekstrak konten dokumen sesuai format yang didukung.
- `buildTopicSamples` — `service-icha-new/src/libs/customer-insight-topic-samples.js:1`: memilih sampel pesan per topik dengan mempertimbangkan keyword.
- `buildTopicDistribution`, `buildReportDetails` — `service-icha-new/src/libs/customer-insight-presentation.js:3`, `:34`: menyiapkan dua bentuk data presentasi laporan yang berbeda.
- `customerMessageWhere` — `service-icha-new/src/libs/customer-insight-classifier.js:28`: membentuk kondisi pencarian pesan pelanggan.

### Frontend Insomnia

- `formatDate` — `fe-insomnia/src/utils/formatedDate.js:1`: memformat tanggal untuk ditampilkan dalam zona waktu WIB.
- `formatCurrency`, `formatRupiah`, `formatId` — `fe-insomnia/src/utils/formatCurrency.js:1`, `:10`, `:15`: masing-masing memformat representasi angka atau mata uang.
- `accountScope`, `pendingKey`, `savePending` — `fe-insomnia/src/lib/stores/customerInsightStore.js:6`, `:7`, `:8`: memisahkan pembentukan identitas akun, kunci penyimpanan, dan penyimpanan metadata analisis.

## O — Open/Closed Principle

- `postToBot(endpoint, payload, options)` — `service-icha-new/src/libs/icha_bot.js:11`: pemanggil dapat memakai endpoint POST bot yang berbeda serta opsi seperti `botId` dan `baseUrl` tanpa menyalin pembentukan URL. Ini titik penggunaan yang dapat dikonfigurasi, bukan bukti bahwa semua perubahan API dapat dilakukan tanpa mengubah helper.
- `session_scope(engine=None)` — `api-icha-bot-ai-new/src/apps/app1/database/session.py:8`: engine dapat dipasok pemanggil; perilaku default menggunakan `get_engine()`. Perlu uji kontrak sebelum menganggap semua engine dapat dipertukarkan.

## L — Liskov Substitution Principle

Belum ada pasangan kelas induk dan implementasi pengganti yang diverifikasi cukup jauh untuk dicatat sebagai penerapan LSP. Kesamaan nama metode atau adanya pewarisan saja tidak membuktikan substitusi aman. Pemeriksaan lanjutan perlu membandingkan kontrak, kondisi input, hasil, dan error setiap implementasi serta tes pemakainya.

## I — Interface Segregation Principle

- `get_message_rows` dan `get_history_rows` — `api-icha-bot-ai-new/src/apps/app1/database/repositories/conversation.py:28`, `:37`: pemanggil dapat memilih operasi pengambilan pesan atau riwayat secara terpisah. Ini contoh pemisahan operasi, bukan bukti adanya interface formal yang sepenuhnya mengikuti ISP.
- `buildTopicDistribution` dan `buildReportDetails` — `service-icha-new/src/libs/customer-insight-presentation.js:3`, `:34`: fungsi diekspor secara terpisah sehingga pemanggil dapat menggunakan operasi yang dibutuhkan.

## D — Dependency Inversion Principle

- `classifyCustomerBubbles(appid, messageIds, { db = prisma } = {})` — `service-icha-new/src/libs/customer-insight-classifier.js:70`: menerima dependensi database melalui opsi dan memiliki default Prisma. Ini memudahkan penggantian untuk pengujian; penggunaan API Prisma secara langsung berarti belum otomatis membuktikan DIP penuh.
- `session_scope(engine=None)` — `api-icha-bot-ai-new/src/apps/app1/database/session.py:8`: menerima engine dari pemanggil, tetapi tetap menggunakan SQLAlchemy `Session` secara langsung. Ini injeksi dependensi parsial, bukan bukti abstraksi penuh.
- `read_image_context(filename, content, user_message, llm=None)` — `api-icha-bot-ai-new/src/apps/app2/controllers/image_reader.py:84`: menerima LLM opsional dari pemanggil, sehingga implementasi model dapat disediakan dari luar. Kesesuaian kontrak pengganti tetap perlu diverifikasi.

## Pekerjaan lanjutan untuk inventaris lengkap

- Tinjau seluruh modul produksi yang belum diperiksa pada ketiga service, termasuk seluruh pemakai dan implementasi alternatif.
- Untuk setiap kandidat OCP/LSP/ISP/DIP, catat kontrak, contoh pemanggil, implementasi yang dapat diganti, dan pengujian yang membuktikan perilakunya.
- Bedakan contoh yang benar-benar memenuhi prinsip, penerapan parsial, dan area yang perlu diperbaiki; jangan menganggap daftar ini mencakup semua fungsi.
