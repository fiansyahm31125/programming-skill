# Pelacakan Clean Code di Insomnia

Tanggal pemeriksaan: 12 November 2026  
Panduan: [index.md](index.md)

## Cakupan

Dokumen ini adalah **inventaris awal**, bukan penilaian seluruh fungsi atau jaminan bahwa setiap file sudah sepenuhnya clean. Contoh dipilih dari kode yang diperiksa di AI Bot Icha, Service Icha, dan frontend Insomnia. Penilaian bersifat kontekstual dan dapat berubah ketika kode diperbarui. Nomor baris dapat bergeser.

## AI Bot Icha

- [`_validate_message`](../../api-icha-bot-ai-new/src/apps/app2/controllers/message_input.py): memusatkan validasi model dan menerjemahkan error validasi ke error request. **Prinsip:** tanggung jawab jelas dan penanganan error.
- [`_bounded_form`](../../api-icha-bot-ai-new/src/apps/app2/controllers/message_input.py): membatasi ukuran aliran multipart dan menutup form di blok `finally`. **Prinsip:** validasi input dan pengelolaan resource.
- [`_get_message_type`](../../api-icha-bot-ai-new/src/apps/app2/controllers/message_input.py): memisahkan penentuan jenis pesan dari alur endpoint. **Prinsip:** nama dan tanggung jawab yang jelas.
- [`receive_message_bot_chatroom`](../../api-icha-bot-ai-new/src/apps/app2/controllers/message_input.py): mengarahkan request JSON dan multipart ke penanganan masing-masing. **Prinsip:** alur utama lebih mudah diikuti; validasi file tetap berada di handler terkait.
- [`read_excel_context`](../../api-icha-bot-ai-new/src/apps/app2/controllers/excel_reader.py): memeriksa format dan batas sebelum memproses workbook. **Prinsip:** validasi pada batas input.
- [`session_scope`](../../api-icha-bot-ai-new/src/apps/app1/database/session.py): mengelola session dan transaksi melalui context manager. **Prinsip:** pengelolaan resource yang eksplisit.
- [`build_knowledge_answer_prompt`](../../api-icha-bot-ai-new/src/apps/app1/controllers/v2/message_bot.py): memisahkan penyusunan prompt dari alur utama chatbot. **Prinsip:** pemisahan tanggung jawab; isi prompt tetap perlu ditinjau secara terpisah.

## Service Icha

- [`postToBot`](../../service-icha-new/src/libs/icha_bot.js): memusatkan pembentukan request POST ke API bot dan mengembalikan body respons. **Prinsip:** pemakaian ulang dan batas integrasi yang jelas.
- [`postClassification`](../../service-icha-new/src/libs/customer-insight-classifier.js): memusatkan percobaan ulang untuk status tertentu dengan batas percobaan dan logging. **Prinsip:** penanganan error eksplisit. Tidak semua error diulang.
- [`validateKnowledgeFile`](../../service-icha-new/src/libs/knowledge-upload.js): memeriksa tipe dan isi file knowledge sebelum diproses. **Prinsip:** validasi input.
- [`buildTopicSamples`](../../service-icha-new/src/libs/customer-insight-topic-samples.js): mengelompokkan dan memilih sampel per topik. **Prinsip:** tanggung jawab algoritma dipisahkan dari controller.

## Frontend Insomnia

- [`formatDate`](../../fe-insomnia/src/utils/formatedDate.js): memusatkan format tanggal yang ditampilkan. **Prinsip:** penggunaan ulang dan nama sesuai tujuan.
- [`formatCurrency` dan `formatRupiah`](../../fe-insomnia/src/utils/formatCurrency.js): memisahkan format mata uang dari komponen UI. **Prinsip:** fungsi dengan tujuan jelas.
- [`accountScope`, `pendingKey`, dan `savePending`](../../fe-insomnia/src/lib/stores/customerInsightStore.js): memisahkan pembentukan scope, kunci, dan penyimpanan metadata. **Prinsip:** tanggung jawab lebih mudah ditelusuri; penanganan kegagalan penyimpanan tetap perlu dinilai sesuai kebutuhan observabilitas.

## Pekerjaan lanjutan

- Periksa fungsi dan pemakainya di seluruh modul produksi yang belum diaudit.
- Catat juga area yang perlu diperbaiki, bukti perilaku, dan risiko perubahan; jangan menilai hanya dari nama atau panjang fungsi.
- Perbarui catatan saat refaktor mengubah lokasi atau perilaku fungsi terkait.
