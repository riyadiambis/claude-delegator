---
name: "ppt-ofilabs-gemini"
description: "Bikin file PPT (.pptx) gaya Ofi Labs dengan sistem desain DK: palet token, skala font, layout konsisten, slot ilustrasi dari Gemini, plus QA render. Pakai saat diminta PPT yang ada gambarnya."
---

# PPT Ofi Labs + Ilustrasi Gemini

Skill ini mengubah prinsip desain DK (Desainer Kreatif) jadi aturan khusus file .pptx. Bahan dasarnya dari better-colors, better-typography, impeccable, grafik-media-sosial, dan desain-carousel. Aturan CSS murni (OKLCH, tabular-nums via CSS, SVGO, Remotion, FFmpeg) tidak dipakai di sini.

## Kapan dipakai
- Diminta bikin PPT (.pptx) yang butuh tampilan rapi dan ada ilustrasi.
- Jangan pakai untuk jawaban singkat atau revisi kecil. Revisi: ubah slide yang berubah saja.
- Kalau PPT dibuat lewat NotebookLM (pipeline bimbel), pakai skill ppt-presentasi-visual, bukan ini.

## Alur kerja (3 tahap)

### Tahap 1. Brief dan arahan
1. Kumpulkan: topik, audiens, tujuan (Persuade: audiens memutuskan atau bertindak; Read: dibaca sendiri), jumlah slide, bahan data.
2. Tulis `arahan.md` berdampingan dengan file output. Isinya: palet, font, skala ukuran, struktur slide, daftar slot ilustrasi, batasan data.
3. Buat daftar slide: nomor, tipe (pembuka, isi, data, penutup), satu pesan utama, ada ilustrasi atau tidak.

### Tahap 2. Prompt ilustrasi untuk Gemini
Setiap slot ilustrasi dikasih satu prompt. Semua prompt diawali blok gaya yang sama supaya gambar seragam:

`STYLE_PREFIX` (isi sekali, pakai di semua prompt): gaya ilustrasi flat vektor, garis tebal, palet [biru Ofi] dan [pink Ofi] plus netral, tanpa teks, tanpa watermark, latar polos satu warna.

Aturan prompt per slot:
- Sebut rasio sesuai slot (contoh 4:3 untuk sisi kanan slide, 16:9 untuk full, 1:1 untuk ikon).
- Latar polos (putih atau warna latar slide) agar mudah menyatu.
- Larang teks di dalam gambar. Semua teks ditulis sebagai teks PPT supaya bisa diedit dan dicari.
- Satu ide per gambar, objek utama di tengah, sisakan ruang kosong di tepi.
- Pakai nama file tetap: `slide-03-ilustrasi.png` (nomor slide + slug).

Keluaran tahap ini: `prompt-gemini.md` berisi tabel nomor slide, nama file, rasio, prompt. User generate di Gemini lalu taruh gambar ke folder `ilustrasi/`.

### Tahap 3. Bangun PPT
- Bangun .pptx dengan pptxgenjs atau python-pptx. Muat skill pptx dulu kalau hasil akhirnya file .pptx.
- Slot ilustrasi: kalau file ada di `ilustrasi/`, sisipkan dengan mode cover atau contain (jangan melar). Kalau belum ada, gambar kotak placeholder berlabel nama file, dan deck tetap bisa dibuka.
- Simpan semua token di satu objek tema di awal skrip. Slide hanya merujuk token, bukan hex mentah.

## Gaya visual
- Gaya tunggal: Ofi Labs. Bersih, profesional, banyak ruang kosong, mudah dikembangkan jadi variasi (pendidikan, laporan, pitch).
- Jangan pakai gaya "buku tulis kotak-kotak": tanpa latar grid kertas, tanpa garis tebal dengan bayangan offset solid, tanpa badge warna-warni ramai, tanpa aksen stabilo. Itu gaya project lain, bukan Ofi Labs.
- Elemen yang dipakai: blok warna bersih, sudut membulat tipis, bayangan lembut atau tanpa bayangan, ikon garis konsisten, ilustrasi datar dari Gemini sebagai titik fokus.
- Semua warna dan font berasal dari tema Ofi Labs (lihat bagian Batasan). PPT harus mengikuti tema itu, bukan nilai yang diketik ulang di tiap slide.

## Sistem desain

### Warna (dari better-colors)
- Pakai hex di PPT. OKLCH hanya buat menyusun palet: jaga lightness yang setara antar warna.
- Token primitif (nilai) dipisah dari token semantis (peran): `bg-gelap`, `bg-terang`, `teks`, `teks-redup`, `aksen-utama` (biru), `aksen-kedua` (pink), `sorot` (penekanan).
- Satu warna satu arti di seluruh dek. Warna tidak boleh jadi satu-satunya penanda makna, selalu pasangkan dengan ikon atau label.
- Satu penekanan visual per slide. Elemen lain netral.
- Kontras diukur pada pasangan teks dan latar yang benar-benar dirender. Target minimal 4.5:1 untuk teks isi, 3:1 untuk teks besar. Slide gelap dicek terpisah.

### Tipografi (dari better-typography)
- Maksimal 3 font. Ambil dari tema Ofi Labs. Kalau tema tidak menyebut font, default judul Baloo 2, isi Nunito. Fallback aman kalau font tidak terpasang: Arial atau Calibri. Catat di arahan.md bahwa font harus terpasang di laptop penyaji, atau ekspor PDF.
- Skala (kanvas 16:9, 13.33 x 7.5 inci):
  - display (judul pembuka): 44 sampai 54 pt, line spacing 1.1
  - judul slide: 32 sampai 40 pt, line spacing 1.2
  - subjudul: 22 sampai 26 pt, line spacing 1.3
  - isi: 18 sampai 22 pt, line spacing 1.4 sampai 1.5 (jangan di bawah 18 pt)
  - caption dan sumber: 12 sampai 14 pt
- Hirarki turun terus: judul > subjudul > isi. Heading tidak pernah lebih kecil dari isi.
- Maksimal sekitar 60 sampai 75 karakter per baris, maksimal 6 poin per slide, satu kalimat pendek per poin.
- Angka data pakai font dengan lebar digit sama (atau rata kanan di kolom) supaya tabel rapi.
- Pakai tanda kutip dan apostrof tipografis. Jangan pakai em dash.

### Layout (dari desain-carousel dan grafik-media-sosial)
- Pembuka dan penutup gelap, slide isi terang.
- Margin aman 0.5 inci dari tepi. Footer konsisten (nomor slide, nama deck) di posisi yang sama.
- Judul tegas di setiap slide isi. Ilustrasi lebar, jangan gambar kecil di pojok.
- Pola slide: (1) pembuka, (2) isi teks + ilustrasi kanan atau kiri, (3) isi poin ikon, (4) data/tabel/grafik, (5) kutipan atau penekanan, (6) penutup + ajakan bertindak.
- Hitung bounding box teks sebelum menaruh. Beri padding aman antara judul, label, badge, dan tepi.

### Data dan isi (dari grafik-media-sosial)
- Jangan buat angka atau persentase baru yang tidak ada di bahan. Data harus faktual dan ada sumber di caption.
- Bersihkan info internal (email, ID, nama agen, path server) sebelum file jadi.

### Motion
- Transisi hanya kalau ada tujuan cerita (contoh fade di pergantian bagian). Jangan di setiap slide.
- Animasi isi (muncul per poin) hanya kalau presenter memang menjelaskan bertahap.

## QA sebelum diserahkan
1. Render ke PDF lalu PNG (LibreOffice) dan lihat tiap slide.
2. Cek: teks terpotong atau tumpang tindih, karakter kotak kosong, gambar melar, kontras slide gelap, ukuran font minimum.
3. Cek ilustrasi: seragam gayanya, tidak ada teks nyasar di dalam gambar, resolusi cukup (minimal 1600 px sisi panjang untuk gambar penuh).
4. Cek data: semua angka punya sumber di bahan, tidak ada info internal.
5. Simpan `arahan.md`, `prompt-gemini.md`, folder `ilustrasi/`, dan file .pptx bersama.

## Batasan
- Skill ini tidak menggenerate gambar. Gambar berasal dari Gemini yang dijalankan user.
- Palet Ofi Labs (duo biru dan pink) dibaca dari satu sumber tema: berkas `tema-ofilabs.json` (atau tema yang sudah dipakai di carousel/desain Ofi Labs sebelumnya). Skill memuat hex dari sana ke objek tema di awal skrip, lalu semua slide merujuk token. Kalau sumbernya tidak ketemu, tanya user sekali, jangan menebak dan jangan memakai warna acak.
- Setelah deck jadi, ekspor juga `tema-ofilabs.json` yang dipakai, supaya deck berikutnya otomatis seragam.