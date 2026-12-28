# Prinsip Membangun Produk Digital

Panduan yang selalu dipakai saat membuat produk digital atau perangkat lunak. Prinsip ini sering disebut Non-Functional Requirements (NFR) atau pilar arsitektur sistem, seperti pada AWS Well-Architected Framework dan standar kualitas ISO/IEC 25010.

## 1. Keandalan dan Ketersediaan (Reliability & Availability)

- **Reliability:** sistem berjalan konsisten tanpa error atau crash, sesuai fungsi yang diharapkan.
- **Availability:** seberapa sering sistem siap diakses pengguna (misalnya target uptime 99,9%).
- **Fault Tolerance / Resilience:** sistem tetap berjalan atau pulih dengan cepat (disaster recovery) saat ada komponen yang gagal atau jaringan terputus.

## 2. Performa dan Efisiensi (Performance & Efficiency)

- **Latency & Speed:** seberapa cepat aplikasi merespons interaksi pengguna (misalnya waktu loading di bawah 2 detik).
- **Resource Efficiency:** memakai CPU, memori, baterai, atau kuota internet seminimal mungkin untuk menyelesaikan tugas.

## 3. Kemudahan Pemeliharaan (Maintainability & Extensibility)

- **Maintainability:** kode mudah dibaca, diperbaiki, dan diperbarui oleh tim di masa depan (Clean Code dan dokumentasi).
- **Extensibility / Modularity:** fitur baru mudah ditambahkan tanpa merombak arsitektur lama dari nol.
- **Testability:** sistem mudah diuji otomatis (unit test, integration test) sebelum dirilis.

## 4. Pengalaman dan Aksesibilitas Pengguna (Usability & Accessibility)

- **Usability:** produk intuitif dan mudah dipahami pengguna baru tanpa buku panduan.
- **Accessibility (a11y):** produk bisa dipakai semua orang, termasuk penyandang disabilitas (dukungan screen reader, kontras warna yang jelas).
- **Compatibility / Portability:** produk berjalan mulus di berbagai perangkat, ukuran layar, dan sistem operasi.

## 5. Keterpantauan (Observability)

- **Monitoring & Logging:** aktivitas sistem bisa dilacak secara real-time (error tracking, analitik penggunaan, audit log), sehingga tim tahu ada masalah sebelum pengguna mengeluh.

## 6. Kepatuhan dan Privasi (Compliance & Privacy)

- Pengelolaan data pengguna mengikuti regulasi yang berlaku (UU PDP di Indonesia atau GDPR), di luar aspek teknis keamanan (security).

## Checklist sebelum rilis

- [ ] Alur utama berjalan tanpa error, dan ada cara pulih saat jaringan atau komponen gagal.
- [ ] Waktu loading dan pemakaian memori, baterai, serta kuota sudah diukur.
- [ ] Kode mudah dibaca, ada dokumentasi, dan ada test otomatis yang lulus.
- [ ] Pengguna baru bisa memakai tanpa panduan.
- [ ] Bisa dipakai dengan keyboard dan screen reader, kontras warna cukup.
- [ ] Sudah dicoba di ukuran layar, perangkat, dan sistem operasi yang ditargetkan.
- [ ] Error tracking dan log aktif.
- [ ] Data pengguna yang dikumpulkan jelas, seperlunya, dan sesuai UU PDP atau GDPR.
