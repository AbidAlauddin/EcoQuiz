# EcoQuiz — Project Context

## 1. Product Overview

**EcoQuiz** adalah media pembelajaran ekonomi berbasis web untuk siswa SMA/SMK yang menggabungkan materi pembelajaran ringkas, contoh kasus sehari-hari, kuis pilihan ganda berbasis kasus (total 80 soal untuk 8 materi), umpan balik otomatis, penghitungan skor, rekomendasi belajar, *leaderboard*, serta formulir masukan pengguna[cite: 12].

### Product Goals

- Menyajikan konsep ekonomi dasar dalam format ringkas yang mudah dipahami siswa SMA/SMK melalui contoh kehidupan sehari-hari[cite: 12].
- Menguji pemahaman siswa melalui kuis berbasis kasus (10 soal pilihan ganda per materi) dengan kunci jawaban dan pembahasan otomatis[cite: 12].
- Memberikan evaluasi hasil belajar berupa skor, jumlah jawaban benar/salah, dan rekomendasi materi yang perlu dipelajari kembali[cite: 12].
- Meningkatkan motivasi belajar secara sehat melalui fitur *Leaderboard* peringkat skor siswa[cite: 12].
- Menyediakan kanal umpan balik (*Halaman Masukan*) bagi siswa dan guru untuk perbaikan kualitas konten dan antarmuka website[cite: 12].

### Target Users & Simplicity Scope

- **Siswa SMA/SMK:** Memilih topik ekonomi, membaca materi, mengerjakan kuis 10 soal per materi, meninjau pembahasan dan rekomendasi belajar, melihat *leaderboard*, serta mengirim masukan[cite: 12].
- **Guru / Pengelola Konten:** Mengelola bank materi dan 80 butir soal/pembahasan serta meninjau rekap skor dan masukan dari pengguna[cite: 12].
- **Batasan Kesederhanaan Tahap Awal:** Fitur *login* kompleks, sistem pembayaran, percakapan (*chat*) antarsiswa, dan simulasi ekonomi kompleks tidak dikembangkan pada tahap awal agar alur aplikasi tetap sederhana dan mudah diakses[cite: 12]. Identitas siswa cukup menggunakan nama/kelas ringan (sesi atau input nama sebelum kuis/leaderboard) atau autentikasi dasar bagi pengelola/admin.

---

## 2. Product Scope and Pedagogical Decisions

### Core User Flow (7 Halaman Utama)

Alur penggunaan website mengikuti urutan sederhana:
`Buka website (Beranda) → Pilih materi → Pelajari materi → Kerjakan kuis → Lihat skor dan pembahasan → Pelajari kembali materi yang belum dipahami → Isi masukan`[cite: 12].

1. **Beranda:** Menampilkan identitas **EcoQuiz**, deskripsi singkat platform, dan tombol aksi utama **"Mulai Belajar"**[cite: 12].
2. **Pilih Materi:** Katalog 8 topik materi ekonomi beserta indikator skor/status penguasaan siswa pada masing-masing materi[cite: 12].
3. **Halaman Materi:** Menampilkan pengertian konsep, konsep penting, rumus (bila ada), contoh sehari-hari, inti pembelajaran, dan ilustrasi sederhana[cite: 12].
4. **Halaman Kuis:** Menampilkan 10 soal pilihan ganda (4 opsi: A, B, C, D) untuk setiap materi[cite: 12].
5. **Halaman Hasil:** Menampilkan skor akhir (0–100), rincian jumlah jawaban benar dan salah, kunci jawaban beserta pembahasan tiap nomor, serta rekomendasi materi yang perlu dipelajari kembali[cite: 12].
6. **Leaderboard:** Menampilkan papan peringkat siswa berdasarkan akumulasi atau rata-rata skor kuis yang diperoleh[cite: 12].
7. **Halaman Masukan:** Formulir sederhana bagi siswa dan guru untuk mengirimkan saran perbaikan website[cite: 12].

### Curriculum Content (8 Materi & 80 Soal)

Website memuat **8 materi ekonomi** yang masing-masing memiliki **10 soal pilihan ganda** (total 80 soal lengkap dengan kunci jawaban dan pembahasan)[cite: 12]:

1. **Materi 1:** Kebutuhan dan Kelangkaan (prioritas kebutuhan, sumber daya terbatas, biaya peluang)[cite: 12].
2. **Materi 2:** Permintaan dan Penawaran (hukum permintaan/penawaran, ceteris paribus, faktor penggeser)[cite: 12].
3. **Materi 3:** Harga Pasar (keseimbangan pasar, *shortage*, *surplus*, sinyal harga)[cite: 12].
4. **Materi 4:** Inflasi (kenaikan harga umum berkelanjutan, penurunan daya beli, indeks harga)[cite: 12].
5. **Materi 5:** Tabungan dan Bunga (manfaat menabung, perhitungan bunga sederhana)[cite: 12].
6. **Materi 6:** Anggaran Uang Saku (alokasi kebutuhan vs keinginan, pencatatan pengeluaran)[cite: 12].
7. **Materi 7:** Biaya Produksi dan Laba (biaya tetap/variabel, perhitungan total pendapatan dan laba/rugi)[cite: 12].
8. **Materi 8:** Kewirausahaan Sederhana (identifikasi peluang, survei konsumen, nilai tambah, promosi digital, risiko usaha)[cite: 12].

### Scoring & Feedback Rules

- **Jumlah soal per materi:** 10 butir pilihan ganda (4 opsi)[cite: 12].
- **Bobot nilai:** Jawaban benar = 10 poin; jawaban salah = 0 poin[cite: 12].
- **Rumus skor:** $\text{Skor} = \text{Jumlah Jawaban Benar} \times 10$ (rentang skor 0–100 per materi)[cite: 12].
- **Umpan Balik & Rekomendasi:** Sistem menampilkan pembahasan alasan di balik jawaban benar serta merekomendasikan siswa mempelajari kembali materi apabila skor belum mencapai kriteria ketuntasan (misal skor < 70 atau < 80)[cite: 12].

---

## 3. Technology and Architecture Decisions

### Established Stack

| Technology | Responsibility |
|---|---|
| Laravel (PHP 8.x) | Application framework, routing, quiz grading, and backend logic |
| MySQL / MariaDB | Relational database for materials, 80 questions, quiz scores, leaderboard, and feedback |
| Laravel Blade | Server-rendered clean views |
| Tailwind CSS | Responsive utility-first styling (mobile, tablet, desktop) |
| Alpine.js / Vanilla JS | Interactive quiz step navigation, instant feedback UI, and client interactions |

### Architectural Constraints

- Pertahankan arsitektur sederhana berbasis **Laravel Blade + Tailwind CSS + Alpine.js**; hindari menambah framework SPA kompleks atau sistem autentikasi berlapis bagi siswa[cite: 12].
- Seluruh 8 materi dan 80 butir soal beserta pembahasan disimpan di tabel MySQL (`materials`, `questions`, `question_options`) melalui **Laravel Seeder** yang idempoten agar siap pakai sejak awal.
- Perhitungan skor kuis dan validasi jawaban benar wajib dilakukan di **sisi server (Backend Controller/Service)**; dilarang mengirim flag `is_correct` ke HTML/JavaScript sebelum kuis dikirim (*submit*) agar kunci jawaban tidak dapat diintip siswa.
- Papan peringkat (*Leaderboard*) dan rekomendasi belajar dihitung secara dinamis dari tabel `quiz_attempts` di database, bukan data statis.

---

## 4. Design System & UI Principles

### Visual Direction

- **Cerah, Edukatif, Ringkas, dan Ramah Siswa SMA/SMK:** Konten materi disusun dalam blok pendek yang mudah dipindai (*Pengertian*, *Konsep Penting*, *Contoh Sehari-hari*, *Inti Pembelajaran*) dilengkapi ilustrasi sederhana yang relevan[cite: 12].
- **Responsif:** Antarmuka wajib nyaman digunakan baik melalui ponsel pintar (*smartphone*) siswa maupun PC/laptop sekolah[cite: 12].

### Color Palette

| Token | Hex | Intended Use |
|---|---|---|
| Primary Emerald | `#059669` | Identitas EcoQuiz, tombol utama ("Mulai Belajar"), indikator jawaban benar |
| Secondary Teal | `#0D9488` | Aksen navigasi dan penekanan kartu materi |
| Soft Mint | `#ECFDF5` | Latar kotak "Inti Pembelajaran" / "Contoh Sehari-hari" |
| Accent Amber | `#D97706` | Peringkat *Leaderboard* dan penanda rekomendasi belajar ulang |
| Background | `#F8FAFC` | Latar utama halaman |
| Text Primary | `#0F172A` | Teks utama dengan kontras baca tinggi |

### Anti-AI-Slop Constraints

- Hindari dekorasi berlebihan, gradien mencolok, atau animasi berat yang memperlambat akses di perangkat siswa.
- Dilarang menampilkan peringkat *Leaderboard*, skor, atau masukan palsu (*dummy*); tampilkan *empty state* yang jujur apabila belum ada riwayat pengerjaan kuis.

---

## 5. Context Boundaries & Source of Truth

- `PROJECT_CONTEXT.md`: Konteks produk, struktur 8 materi & 80 soal, aturan penilaian, dan prinsip desain (dokumen ini).
- `PROGRESS.md`: Status aktual pengerjaan setiap halaman, database seeder, pengujian, dan prioritas berikutnya.
- `AGENTS.md`: Panduan wajib bagi AI coding agent dalam pengembangan dan pengujian **EcoQuiz**.