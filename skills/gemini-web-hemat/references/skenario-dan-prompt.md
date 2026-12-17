# Skenario dan template prompt (baca hanya saat dibutuhkan)

Semua template memakai format hasil yang sama di akhir (lihat "Format hasil standar"). Isi KONTEKS maksimal 5 baris.

## Format hasil standar (tempel di akhir setiap prompt)

```
Kerjakan selengkapnya di sini.
Di akhir, tulis ringkasan maksimal 300 kata di antara penanda <<<HASIL dan HASIL>>>, berisi:
1. Temuan atau ide utama
2. Angka atau data penting beserta link sumbernya
3. Hal yang masih belum pasti
```

## 1. Deep research
```
[TUJUAN] (untuk apa hasil ini)
[KONTEKS] (topik, wilayah, rentang tahun, hal yang sudah diketahui)
[TUGAS] Lakukan deep research. Beri sumber berupa link asli. Pisahkan fakta dan dugaan.
```
Gabungkan beberapa pertanyaan kecil jadi satu prompt bernomor, supaya cukup satu kali kirim.

## 2. Ringkas banyak paper jadi tabel
```
[TUJUAN] Bahan tinjauan pustaka tentang (topik).
[TUGAS] Dari dokumen yang saya unggah, buat tabel: judul, tahun, metode, data, hasil utama, kelemahan. Satu baris per paper.
```
Pengguna yang mengunggah file. Angka penting yang akan masuk naskah dicek ke sumber aslinya.

## 3. Gambar atau ilustrasi
Alat "Buat gambar" harus tercentang. Tulis semua teks yang harus muncul di gambar secara persis, sebut warna, rasio, dan gaya. Satu gambar per kirim. Setelah jadi, ikuti langkah gambar di mode otomatis (izin unduh, lalu salin ke tujuan). Kalau gambarnya mengandung diagram atau teks, tulis semua teksnya persis di prompt dan periksa hasilnya sekali.

## 4. Bank soal per bab
```
[TUGAS] Buat (jumlah) soal (jenjang, bab). Sertakan kunci jawaban dan pembahasan satu kalimat.
```
Claude mengecek beberapa sampel dan kunci jawabannya, karena Gemini bisa salah.

## 5. Dokumen scan atau penuh gambar
```
[TUGAS] Ubah dokumen ini jadi Markdown ringkas. Pertahankan angka dan tabel. Deskripsikan gambar penting dalam satu kalimat.
```
Gambar yang detailnya penting (grafik berangka, tabel, screenshot error) tetap dikirim langsung ke Claude.

## 6. NotebookLM
Pengguna membuat notebook dan mengunggah sumber. Claude menyusun pertanyaan, meminta jawaban singkat dengan nomor sitasi. Satu notebook per topik, dipakai ulang tanpa unggah ulang. Alur PPT bimbel lewat NotebookLM yang sudah ada tidak diubah.

## 7. Canvas, prototipe, game belajar
Minta satu berkas HTML mandiri. Ambil link share atau minta pengguna melihat preview sendiri. Jangan membaca seluruh kodenya kecuali diminta.

## 8. Ide riset atau produk
Minta 3 sampai 5 opsi dengan kelebihan dan risikonya.

## Contoh lain yang cocok dilempar ke Gemini
- Naskah: draf pertama dan revisi bolak-balik di Gemini, versi yang lumayan dibawa ke Claude untuk review dan cari celah.
- Konten: naskah, storyboard, dan gambar Ofi Stories; Claude memberi masukan cerita.
- Bahasa: latihan percakapan atau kuis Jepang dan Inggris di Gemini Live.
- Lamaran kerja: riset perusahaan dan draf surat di Gemini, Claude memoles versi akhir.

## Jangan dilempar
Pertanyaan singkat, hal yang bisa Claude jawab langsung, atau tugas yang hasilnya harus dibaca utuh dan panjang di Claude.
