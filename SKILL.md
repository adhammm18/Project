---
name: cartoon-short-2d-semi-3d
description: Membuat paket lengkap video kartun pendek (cartoon short) bergaya 2D semi-3D, mulai dari skrip singkat, gambar referensi karakter/adegan, hingga video animasi vertikal. Gunakan saat pengguna meminta membuat kartun pendek, animasi pendek, cartoon short, animasi 2D semi-3D, atau konten video kartun untuk TikTok, Reels, dan YouTube Shorts.
allowed-tools: image_gen video_generation
---
# cartoon-short-2d-semi-3d

Keahlian ini menghasilkan paket produksi lengkap untuk video kartun pendek bergaya 2D semi-3D dalam format vertikal 9:16, mencakup skrip singkat, gambar referensi visual, dan klip video animasi.

## Kapan Digunakan

- Pengguna meminta membuat "cartoon short", "kartun pendek", atau "animasi pendek".
- Pengguna menginginkan gaya visual 2D semi-3D (kartun 2D berlapis dengan pencahayaan dan bayangan volumetrik 3D).
- Pengguna membuat konten animasi cerita singkat untuk TikTok, Instagram Reels, atau YouTube Shorts.

## Standar Visual dan Format

- **Rasio aspek default:** Gunakan rasio vertikal `9:16` untuk gambar referensi dan video, kecuali pengguna secara eksplisit meminta rasio lain (seperti `16:9` atau `1:1`).
- **Gaya visual 2D semi-3D:** Gabungkan garis luar (line art) dan ekspresi kartun 2D yang tegas dengan komposisi berlapis (foreground, midground, background), bayangan lembut berdimensi, rim light, serta pencahayaan volumetrik 3D agar karakter terasa hidup dan memiliki kedalaman ruang.
- **Konsistensi prompt:** Tulis deskripsi prompt visual untuk `image_gen` dan `video_generation` dalam bahasa Inggris yang ringkas dan spesifik agar hasil model visual lebih akurat, sementara skrip dan dialog mengikuti bahasa permintaan pengguna.

## Langkah Kerja

### 1. Susun Konsep dan Skrip Singkat

- Tentukan premis cerita berdurasi singkat (sekitar 5-15 detik per klip) dengan satu hook pembuka yang kuat, satu aksi utama yang jelas, dan penutup atau punchline yang mudah dipahami.
- Tulis skrip ringkas berisi: judul, durasi target, deskripsi visual adegan, serta narasi atau dialog singkat (jika diperlukan).

### 2. Buat Gambar Referensi Adegan

- Panggil `image_gen:generate_image` dengan `aspect_ratio: "9:16"` untuk membuat keyframe pembuka yang menjadi patokan desain karakter, palet warna, dan pencahayaan.
- Sertakan deskripsi gaya wajib di dalam prompt, misalnya: *"layered 2D cartoon illustration with 3D volumetric lighting, soft ambient occlusion shadows, subtle rim light, rich depth of field, vibrant expressive character design"*.
- Gunakan satu gambar referensi utama yang paling mewakili adegan pembuka agar animasi video tetap konsisten.

### 3. Hasilkan Video Animasi

- Panggil `video_generation:generate_video_from_inputs` dengan memasukkan nama file gambar referensi dari langkah 2 ke parameter `image_references`.
- Tulis `prompt` sebagai frasa nomina yang menjelaskan gerakan karakter, perubahan ekspresi, pergerakan kamera ringan (seperti *subtle push-in* atau *parallax pan*), dan suasana pencahayaan tanpa mengulang detail statis yang sudah ada di gambar referensi.
- Jika hanya satu panggilan video per giliran yang diizinkan, selesaikan satu klip utama terlebih dahulu sebelum melanjutkan adegan berikutnya jika diminta pengguna.

### 4. Sajikan Hasil ke Pengguna

- Tampilkan gambar referensi secara inline sesuai aturan penyajian gambar, lalu sampaikan skrip singkat (hook, aksi adegan, dan dialog/narasi) secara ringkas.
- Biarkan pemutar video dari hasil alat tampil otomatis tanpa menuliskan ulang URL, jalur file, atau nama file referensi mentah.

## Hal yang Perlu Dihindari

- Jangan membuat video langsung tanpa gambar referensi ketika karakter membutuhkan konsistensi gaya 2D semi-3D, karena gambar referensi menjaga desain dan pencahayaan tetap stabil.
- Jangan menumpuk terlalu banyak adegan atau dialog panjang dalam satu short; fokus pada satu momen visual yang ekspresif.
- Jangan lupa menyertakan `aspect_ratio: "9:16"` saat memanggil `image_gen:generate_image` kecuali pengguna meminta format lain.
