# ArahKarirIT — versi statis tanpa database

Website ini menggunakan HTML, CSS, dan JavaScript. Tidak membutuhkan PHP, MySQL, XAMPP, atau file database.

## Menjalankan secara lokal
- Buka `index.html` di browser, atau jalankan Live Server dari VS Code.

## Deploy ke Vercel
1. Buat repository GitHub dan unggah seluruh isi folder ini.
2. Import repository tersebut di Vercel.
3. Framework Preset: Other.
4. Build Command dan Output Directory dapat dikosongkan (atau Output Directory `.`).
5. Deploy.

## Penyimpanan riwayat
Riwayat konsultasi disimpan menggunakan `localStorage` pada browser/perangkat pengguna. Riwayat hanya tersedia di browser dan perangkat yang sama. Jika data situs/browser dihapus atau pengguna berpindah perangkat/browser, riwayat tidak otomatis ikut pindah. Tidak ada akun/login maupun sinkronisasi cloud.

## Metode
Sistem menggunakan metode **Certainty Factor (CF)**. Jawaban pengguna (nilai keyakinan 0 sampai 1) dikalikan bobot CF pakar tiap pertanyaan (minat 0,6; kompetensi 0,8): `CF(H,E) = CF user x CF pakar`. Nilai tiap pertanyaan pada karier yang sama digabung dengan rumus CF paralel: `CFcombine = CFold + CFnew x (1 - CFold)`. Karier diurutkan dari CF gabungan tertinggi. Bobot pakar masih nilai demonstrasi dan basis pengetahuan (pertanyaan) wajib divalidasi pakar/dosen sebelum dipakai sebagai hasil penelitian. Skor adalah kecocokan indikatif, bukan probabilitas diterima kerja atau ukuran objektif kemampuan.

## Rekomendasi Kursus & Sertifikasi
Menu Kursus & Sertifikasi menyediakan katalog statis yang dapat difilter berdasarkan bidang, tingkat, dan biaya. Hasil tes juga menampilkan pilihan belajar untuk tiga karier teratas. Tautan mengarah ke halaman resmi penyelenggara; periksa kembali biaya, ketersediaan, dan persyaratan pada situs masing-masing karena dapat berubah.

## File
- `index.html`: struktur halaman
- `style.css`: tampilan
- `app.js`: navigasi, tes, perhitungan CF, rekomendasi belajar, dan riwayat lokal
- `learning.js`: katalog kursus dan program sertifikat dari penyelenggara resmi
- `careers.js`: data profesi dan pertanyaan


Katalog Kursus & Sertifikasi mencakup seluruh 12 bidang karier pada `careers.js`, termasuk enam bidang tambahan: Mobile App Developer, Cloud Engineer, DevOps Engineer, Database Administrator, QA Engineer / Software Tester, dan IT Business Analyst. Harga dan ketersediaan program dapat berubah; pengguna diarahkan untuk memeriksa detail pada situs resmi penyelenggara.
