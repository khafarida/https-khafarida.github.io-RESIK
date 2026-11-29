[dokumentasi_proyek_resik.md](https://github.com/user-attachments/files/35568406/dokumentasi_proyek_resik.md)
# RESIK — Ruang Edukasi Sampah Interaktif dan Kreatif (SDGs 12)

**RESIK** adalah media pembelajaran digital interaktif berbasis web untuk siswa Sekolah Dasar (SD) yang mengusung topik pengelolaan sampah berkelanjutan sesuai **SDGs 12 (Konsumsi dan Produksi yang Bertanggung Jawab)**.

Aplikasi ini dirancang ringan, responsif (*mobile-first*), ramah anak dengan estetika ilustrasi *watercolor ink* (palet hijau sage, hijau daun, krem, dan putih), dilengkapi fitur narasi suara **Suara Bu Ida** berbasis *Web Speech API*, serta dapat di-hosting secara statis di **GitHub Pages** tanpa memerlukan backend maupun API key.

## Tujuan Pembelajaran & Landasan Pedagogis

RESIK mengintegrasikan empat dimensi literasi lingkungan untuk siswa SD dengan bahasa yang sederhana, akurat, dan sesuai perkembangan usia:

1. **Pengetahuan (*Knowledge*):** Mengenal perbedaan sampah organik, anorganik, dan B3/residu serta keterkaitannya dengan SDGs 12.

2. **Keterampilan Kognitif (*Cognitive Skills*):** Berlatih memilah melalui permainan mencocokkan, menganalisis dampak sampah pada gambar situasi lingkungan, serta melakukan observasi lapangan terbimbing.

3. **Sikap (*Attitude*):** Menumbuhkan rasa peduli, kehati-hatian terhadap limbah berbahaya (B3), serta kesadaran menjaga kebersihan bersama.

4. **Perilaku Bertanggung Jawab (*Responsible Behavior*):** Mendorong pembiasaan praktis prinsip **5R** (*Refuse, Reduce, Reuse, Recycle, Rot*) melalui misi observasi dan komitmen refleksi.

> **Catatan Privasi Siswa:** Aplikasi ini dirancang aman untuk anak dan **tidak mengumpulkan nama lengkap, alamat, nomor telepon, maupun data pribadi siswa**. Seluruh progres belajar dan catatan pengamatan disimpan secara lokal di perangkat pengguna melalui `localStorage`.

## 10 Bagian Utama Aplikasi

 1. **Splash Screen:** Halaman pembuka dengan ilustrasi sampul taman sekolah bersama Bu Ida (`Senyum Ceria Bu Ida di Taman.png` dilengkapi ilustrasi cadangan SVG) dan tombol besar **Mulai Belajar**.

 2. **HOME (Beranda):** Maskot Bumi bergaya *watercolor ink*, indikator progres belajar otomatis, dan 6 kartu menu utama.

 3. **Ayo Kenali:** Penjelasan sampah **Organik**, **Anorganik**, dan **B3/Residu** lengkap dengan ilustrasi dan aktivitas mencocokkan interaktif.

 4. **Kenali Dampak:** Penjelasan dampak sampah terhadap **tanah, air, udara, hewan, dan manusia**, disertai aktivitas **Analisis Gambar**.

 5. **Belajar 5R:** Kartu interaktif **Refuse, Reduce, Reuse, Recycle, dan Rot** dengan contoh kontekstual di sekolah dan rumah.

 6. **Misi RESIK:** Empat pos pengamatan sekolah (**Kantin, Halaman, Kelas, dan Tempat Sampah**) dengan kode QR SVG deterministik, tautan misi, serta **Lembar Pengamatan Digital**.

 7. **Kuis RESIK:** 12 soal pilihan ganda seputar SDGs 12, jenis sampah, dampak, dan 5R dengan skor otomatis, umpan balik langsung benar/salah, pembahasan, dan tombol ulangi.

 8. **Refleksi:** Formulir refleksi pengetahuan, sikap, dan pilihan komitmen aksi lingkungan mingguan.

 9. **Apresiasi:** Lencana digital **Sahabat Bumi** dan ringkasan capaian belajar dari setiap bagian.

10. **Penutup:** Pesan motivasi ramah anak dan tombol navigasi kembali ke beranda atau halaman sampul.

## Fitur Utama

* **Suara Bu Ida (Text-to-Speech):** Membacakan penjelasan tiap bagian, kartu materi, maupun soal kuis dengan tempo yang dapat diatur (*Sangat Pelan*, *Lemah Lembut*, *Normal*).

* **Pelacakan Progres Lokal (`localStorage`):** Menyimpan status penyelesaian materi, permainan mencocokkan, catatan observasi, skor kuis, dan refleksi secara otomatis di browser.

* **QR Code Misi Mandiri (Tanpa API Eksternal):** Matriks QR pada setiap pos Misi RESIK dihasilkan langsung menggunakan SVG deterministik di sisi klien.

* **Aksesibilitas Ramah Anak:** Kontras warna terjaga, ukuran tombol besar untuk layar sentuh, dukungan navigasi keyboard (`focus-visible`), `alt text` dan label ARIA pada ilustrasi SVG, serta dukungan `prefers-reduced-motion`.

## Struktur Folder Proyek

Untuk penerapan versi mandiri satu berkas (*single-file bundle*) yang siap digunakan langsung:

```
resik-sdgs12/
├── index.html                           # Aplikasi utama (HTML5, CSS3/Tailwind, SVG, & JavaScript)
├── Senyum Ceria Bu Ida di Taman.png     # Gambar latar halaman pembuka (Splash Screen)
└── README.md                            # Dokumentasi proyek & panduan deployment

```

*(Opsional)* Jika Anda ingin memecah berkas untuk pengembangan modular di repositori:

```
resik-sdgs12/
├── index.html
├── css/
│   ├── style.css
│   └── responsive.css
├── js/
│   ├── main.js
│   ├── navigation.js
│   └── quiz.js
├── assets/
│   ├── images/
│   │   └── Senyum Ceria Bu Ida di Taman.png
│   └── icons/
├── data/
│   └── questions.json
└── README.md

```

## Cara Menjalankan Secara Lokal

1. Pastikan berkas `index.html` dan gambar sampul `Senyum Ceria Bu Ida di Taman.png` berada di dalam folder yang sama.

2. Buka berkas `index.html` menggunakan browser modern (Google Chrome, Microsoft Edge, Mozilla Firefox, atau Safari), **atau** jalankan server lokal sederhana agar fitur suara (`speechSynthesis`) berjalan optimal:

   ```
   # Menggunakan Python 3
   python -m http.server 8080
   
   ```

3. Buka alamat `http://localhost:8080` di browser Anda.

## Panduan Deployment ke GitHub Pages

1. Buat repositori baru di [GitHub](https://github.com) (misalnya bernama `resik-sdgs12`).

2. Unggah seluruh berkas proyek (`index.html`, `Senyum Ceria Bu Ida di Taman.png`, dan `README.md`) ke branch `main`.

3. Masuk ke menu **Settings** pada repositori GitHub Anda.

4. Pada bilah samping kiri, pilih **Pages**.

5. Di bagian **Build and deployment**:

   * Pada **Source**, pilih **Deploy from a branch**.

   * Pada **Branch**, pilih `main` dan folder `/ (root)`, lalu klik **Save**.

6. Tunggu 1–2 menit hingga GitHub selesai memublikasikan situs. Tautan website RESIK akan tersedia di:
   `https://<username-github-anda>.github.io/resik-sdgs12/`

## Lisensi & Penggunaan Edukasi

Media pembelajaran **RESIK** bebas digunakan dan disesuaikan oleh guru, siswa, maupun pegiat literasi lingkungan untuk kegiatan belajar mengajar di Sekolah Dasar.
