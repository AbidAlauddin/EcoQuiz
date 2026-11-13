# EcoQuiz — Project Progress

## 1. Current Status

- **Current Phase:** Fase 1 — Persiapan & Fondasi Database
- **Current Priority:** Inisialisasi proyek Laravel, skema tabel MySQL, dan seeding 8 materi + 80 soal pilihan ganda
- **Last Updated:** 2026-11-13
- **Overall Status:** In Progress (Naskah Materi & 80 Soal Selesai, Memasuki Tahap Development Web)

> Dokumen ini mencatat progres aktual pengembangan website **EcoQuiz**. Perbarui status setelah setiap fitur selesai diimplementasikan dan diuji.

---

## 2. Feature Progress

| Feature / Page | Status | Completion Criteria | Notes |
|---|---|---|---|
| Naskah Kurikulum (8 Materi & 80 Soal) | COMPLETED | 8 materi ekonomi + 80 soal PG beserta kunci jawaban dan pembahasan lengkap | Terdokumentasi pada `Panduan_EcoQuiz_Revisi_80_Soal.docx` |
| Fondasi Laravel & Database MySQL | NOT STARTED | Proyek Laravel terpasang, migrasi `materials`, `questions`, `question_options`, `quiz_attempts`, dan `feedbacks` berjalan | Prioritas utama saat ini |
| Seeder 8 Materi & 80 Soal | NOT STARTED | Seluruh 8 materi dan 80 butir soal beserta pembahasan ter-seed secara idempoten ke MySQL | Menggunakan `DatabaseSeeder` |
| Halaman Beranda (`/`) | NOT STARTED | Menampilkan identitas EcoQuiz, deskripsi singkat, alur belajar, dan tombol "Mulai Belajar" | Responsif mobile & desktop |
| Halaman Pilih Materi (`/materi`) | NOT STARTED | Menampilkan 8 kartu topik ekonomi beserta status/skor terbaik siswa pada tiap materi | Terhubung ke sesi siswa |
| Halaman Materi (`/materi/{slug}`) | NOT STARTED | Menampilkan pengertian, konsep penting, rumus, contoh sehari-hari, ilustrasi sederhana, dan tombol kerjakan kuis | Disusun dalam blok ringkas |
| Halaman Kuis (`/materi/{slug}/kuis`) | NOT STARTED | Menampilkan 10 soal PG (A–D), navigasi soal, serta pengiriman jawaban ke backend tanpa membocorkan kunci | Skor = jumlah benar × 10 |
| Halaman Hasil & Pembahasan (`/hasil/{attempt}`) | NOT STARTED | Menampilkan skor (0–100), jumlah benar/salah, kunci + pembahasan tiap soal, dan rekomendasi materi | Otomatis muncul setelah submit |
| Halaman Leaderboard (`/leaderboard`) | NOT STARTED | Menampilkan peringkat siswa berdasarkan skor kuis dari database dengan filter per materi atau keseluruhan | Tanpa data dummy |
| Halaman Masukan (`/masukan`) | NOT STARTED | Formulir masukan dari siswa dan guru tersimpan ke tabel `feedbacks` | Tersedia validasi input |
| Panel Admin/Guru Ringan (Opsional/CRUD) | NOT STARTED | Halaman pengelolaan materi, soal, dan pembacaan daftar masukan pengguna | Dilindungi autentikasi dasar |

---

## 3. Development Checklist

### Fase 1: Fondasi & Seeding Konten (80 Soal)
- [ ] Instalasi proyek Laravel & konfigurasi database MySQL
- [ ] Pembuatan migration & model: `Material`, `Question`, `QuestionOption`, `QuizAttempt`, `QuizAttemptAnswer`, `Feedback`
- [ ] Pembuatan `EcoQuizContentSeeder` untuk memasukkan 8 materi lengkap beserta 80 soal pilihan ganda dan pembahasannya
- [ ] Pembuatan aset ilustrasi sederhana (SVG/gambar) untuk 8 topik materi ekonomi

### Fase 2: Alur Belajar & Kuis Siswa
- [ ] Pembuatan layout utama responsif (`layouts/app.blade.php`) dengan navigasi: Beranda, Materi, Leaderboard, Masukan
- [ ] Pembuatan Halaman Beranda (`welcome.blade.php`) dan Halaman Pilih Materi (`materials/index.blade.php`)
- [ ] Pembuatan Halaman Detail Materi (`materials/show.blade.php`)
- [ ] Pembuatan identitas sesi ringan siswa (input Nama & Kelas sebelum mulai kuis agar skor tercatat di Leaderboard tanpa login kompleks)
- [ ] Pembuatan Halaman Kuis 10 Soal (`quizzes/show.blade.php`) dan logika penilaian backend (`QuizController@submit`)
- [ ] Pembuatan Halaman Hasil, Pembahasan, dan Rekomendasi Belajar (`quizzes/result.blade.php`)

### Fase 3: Leaderboard, Masukan & Pengujian
- [ ] Pembuatan Halaman Leaderboard (`leaderboard/index.blade.php`)
- [ ] Pembuatan Halaman Formulir Masukan Siswa & Guru (`feedback/create.blade.php`)
- [ ] Pengujian otomatis PHPUnit (perhitungan skor $N \times 10$, proteksi kunci jawaban saat kuis berlangsung, urutan leaderboard, dan validasi form masukan)
- [ ] Pengujian tampilan responsif di browser (mobile & desktop)

---

## 4. Recent Changes

### 2026-11-13 — Inisiasi Dokumentasi Proyek & Pemetaan Naskah 80 Soal
- Menyusun dokumentasi konteks proyek (`PROJECT_CONTEXT.md`), pelacakan progres (`PROGRESS.md`), dan panduan pengembangan (`AGENTS.md`) berdasarkan dokumen spesifikasi `Panduan_EcoQuiz_Revisi_80_Soal.docx`.
- Memetakan 8 topik materi ekonomi (Kebutuhan & Kelangkaan, Permintaan & Penawaran, Harga Pasar, Inflasi, Tabungan & Bunga, Anggaran Uang Saku, Biaya Produksi & Laba, Kewirausahaan Sederhana) beserta 80 butir soal siap *seeding*.

---

## 5. Known Issues & Risks

- **Identitas Siswa Tanpa Login Kompleks:** Sesuai prinsip kesederhanaan tahap awal (tanpa registrasi/login rumit bagi siswa), sistem perlu menyediakan modal/form input **Nama Lengkap** dan **Kelas** saat siswa pertama kali mengerjakan kuis sehingga hasil skor tetap dapat ditampilkan secara akurat pada halaman *Leaderboard*.
- **Ilustrasi Materi:** Halaman materi mensyaratkan adanya ilustrasi sederhana; perlu disiapkan 8 ilustrasi SVG/infografis ringan yang relevan dengan tiap topik ekonomi agar tidak membebani waktu muat halaman.

---

## 6. Next Steps

1. Membuat struktur migrasi database MySQL (`materials`, `questions`, `question_options`, `quiz_attempts`, `feedbacks`).
2. Menulis `EcoQuizContentSeeder` yang memuat seluruh 8 materi dan 80 soal pilihan ganda dari dokumen panduan.
3. Membangun halaman Beranda, Pilih Materi, dan Halaman Detail Materi.