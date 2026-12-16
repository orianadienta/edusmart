# EDUSmart

EDUSmart adalah website informasi dan pendaftaran untuk lembaga bimbingan belajar tatap muka. Pengunjung dapat melihat profil lembaga, memilih program belajar sesuai jenjang, membaca pertanyaan yang sering diajukan, dan mengisi formulir pendaftaran.

Proyek ini hanya berisi sisi frontend. Tidak ada backend, database, atau API. Semua konten berasal dari file di dalam repositori, dan data formulir hanya disimpan di browser pengguna.

## Fitur

- Halaman beranda dengan hero, ringkasan tentang EDUSmart, dan testimoni siswa.
- Modal promo yang muncul satu kali untuk setiap sesi browser.
- Halaman tentang yang memuat profil lembaga, visi dan misi, serta daftar tutor.
- Daftar program untuk SD, SMP, SMA IPA, dan SMA IPS, lengkap dengan halaman detail untuk setiap program.
- Halaman FAQ dengan pertanyaan yang dikelompokkan per kategori dan dapat dibuka dan ditutup.
- Formulir pendaftaran dengan data yang disimpan di `localStorage`.
- Navbar responsif dengan menu samping untuk tampilan mobile.
- Tampilan yang menyesuaikan ukuran layar menggunakan Tailwind CSS.

## Teknologi

| Kebutuhan | Teknologi |
| --- | --- |
| Framework | Vue 3 (Composition API dengan `<script setup>`) |
| Build tool | Vite 7 |
| Routing | Vue Router 4 |
| Styling | Tailwind CSS 4 melalui `@tailwindcss/vite` |
| Komponen UI | Headless UI untuk Vue (modal dan transisi) |
| Ikon | Heroicons dan Iconify |
| Kualitas kode | ESLint dan Prettier |
| Deployment | GitHub Pages melalui `gh-pages` |

## Kebutuhan Sistem

- Node.js versi `^20.19.0` atau `>=22.12.0`
- npm

## Cara Menjalankan

1. Unduh atau clone repositori ini, lalu masuk ke folder proyek.

2. Pasang dependensi.

   ```sh
   npm install
   ```

3. Jalankan server pengembangan.

   ```sh
   npm run dev
   ```

4. Buka alamat yang ditampilkan di terminal. Karena `base` pada `vite.config.js` diatur ke `/edusmart/`, alamat lokalnya biasanya `[http://localhost:5173/edusmart/](http://localhost:5173/edusmart/)`.

## Daftar Rute

| Rute | Halaman |
| --- | --- |
| `/` | Beranda |
| `/about` | Tentang EDUSmart |
| `/program` | Daftar program |
| `/program/:id` | Detail program, dengan `id` berupa `sd`, `smp`, `ipa`, atau `ips` |
| `/faq` | Pertanyaan yang sering diajukan |
| `/daftar` | Formulir pendaftaran 

