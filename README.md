# Tulis Huruf Hijaiyah

Game untuk anak PAUD/TK belajar menulis 29 huruf hijaiyah. Setiap huruf tampil sebagai jalur tebal. Anak mulai dari angka 1, lalu menarik jari (atau mouse) mengikuti panah sampai jalurnya penuh warna.

**Main sekarang:** https://ummumirza001-hash.github.io/Nulis-Huruf/

## Cara bermain
1. Pilih kelompok huruf: Alif–Kha, Dal–Dhad, Tha–Qaf, Kaf–Ya, Semua Huruf (29 huruf, Alif sampai Ya), atau Acak (6 huruf).
2. Pilih contoh menulis:
   - **Tampilkan**: sebelum anak menulis, contoh menulis berjalan sendiri dulu.
   - **Langsung Tulis**: contoh hanya muncul jika tombol "Lihat Contoh" ditekan.
3. Sentuh angka 1 dan tarik jari mengikuti panah oranye. Kalau jari diangkat, lanjutkan dari bulatan putih.
4. Ikuti goresan berikutnya (angka 2, 3, …). Titik huruf cukup diketuk.
5. Kalau keluar jalur, anak diminta mengikuti panah lagi. Nilai bintang 1–3 dihitung dari berapa kali anak keluar jalur.
6. Di akhir permainan, semua huruf yang ditulis tampil di "buku tulis" beserta bintangnya.

## Fitur
- Setiap huruf diucapkan dengan rekaman suara guru (folder `audio/`).
- Tombol **Lihat Contoh** dan **Ulangi** di setiap huruf.
- Tombol jeda dan tombol untuk mematikan suara.
- Guru bisa melihat semua jalur huruf dan urutan goresannya di `index.html#semua`:
  https://ummumirza001-hash.github.io/Nulis-Huruf/#semua

## Mengubah bentuk huruf
Bentuk dan urutan goresan setiap huruf ada di daftar `LETTERS` di `index.html`:
- Teks yang diawali `M…` adalah jalur yang ditarik. Ukuran kotaknya 300×300.
- Pasangan `[x, y]` adalah titik yang cukup diketuk.

Urutan dalam daftar sama dengan urutan angka di layar.

## Teknis
Satu file `index.html` (HTML, CSS, JavaScript), ditambah `logo.png` dan rekaman di folder `audio/`. Tidak perlu instalasi apa pun.

Bagian dari game **Mengenal Huruf Hijaiyah**: https://ummumirza001-hash.github.io/Mengenal-Hijaiyah/

Game lain:
- **Tangkap Huruf**: https://ummumirza001-hash.github.io/Tangkap-Huruf/
- **Buka Kartu**: https://ummumirza001-hash.github.io/Buka-Kartu/
- **Mancing Huruf**: https://ummumirza001-hash.github.io/Mancing-Huruf/
- **Sambung Huruf**: https://ummumirza001-hash.github.io/Sambung-Huruf/

Dibuat oleh Syafaatus Syarifah, PAUD KB TAUD SaQu Zidna Ilma.
