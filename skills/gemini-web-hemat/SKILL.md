---
name: gemini-web-hemat
description: Lempar tugas ke Gemini WEB atau NotebookLM lewat browser (otomatis, bawaan) atau salin-tempel (cadangan), lalu bawa hanya ringkasannya ke Claude. Pakai untuk deep research, tanya jawab bersumber atas kumpulan paper, ekstrak dokumen scan atau panjang jadi MD, gambar, Gemini Canvas, dan brainstorm ide. Bukan untuk mengubah berkas repo (itu gemini-eksekutor).
---

# Gemini Web Hemat

Claude = penyusun prompt, analis, dan validator. Gemini web = mesin pekerjaan panjang.
Yang masuk ke Claude hanya ringkasan, bukan seluruh proses di Gemini.

Template prompt dan detail per skenario ada di `references/skenario-dan-prompt.md`. Buka berkas itu hanya saat menyusun prompt.

## Pembagian dengan skill lain (jangan tumpang tindih)

| Skill | Jalur | Untuk |
|---|---|---|
| `gemini-web-hemat` (ini) | Gemini web di browser, atau salin-tempel | Riset, gambar, Canvas, ide, teks panjang. Tidak menyentuh berkas repo. |
| `gemini-eksekutor` | CLI `agy` di terminal | Menulis/mengubah kode dan berkas repo, audit kode baca-saja. |
| `atur-model` | Model dan effort Claude | Memilih Opus/Sonnet/Haiku dan kapan melempar ke salah satu jalur Gemini. |

Aturan cepat: hasilnya berupa perubahan berkas di repo, pakai `gemini-eksekutor`. Hasilnya berupa pengetahuan, ide, gambar, atau preview, pakai skill ini.

## Pilih jalur termurah per skenario

| Skenario | Jalur |
|---|---|
| Satu gambar atau jawaban pendek sekali jadi | Claude menulis prompt, pengguna menempelkannya sendiri |
| Deep research, ringkasan banyak paper | Otomatis: kirim sekali, lalu berhenti dan tunggu "cek" |
| Sumber tetap yang ditanya berulang | NotebookLM, dipakai ulang tanpa unggah ulang |
| Beberapa pertanyaan kecil sekaligus | Gabung jadi satu prompt bernomor, satu kali kirim |
| Dokumen scan, slide, atau penuh gambar | Lewat Gemini jadi MD, Claude hanya baca MD-nya |
| Teks pendek, gambar dengan detail penting, file yang akan diedit | Langsung ke Claude, tanpa Gemini |

Sebelum riset baru, kalau vault catatan pengguna tersedia, cek dulu apakah topiknya sudah pernah dikerjakan, supaya tidak mengulang. Hasil riset yang berguna ditawarkan untuk dicatat ke vault.

## Model dan effort Gemini web

Selalu pilih model **Neon** dengan Tingkat penalaran **Tinggi**. Kalau pilihan itu tidak muncul, pakai model terkuat yang tersedia dan sebutkan ke pengguna.

## Batas wajar otomatisasi (wajib)

Otomatisasi berjalan terbuka di akun pengguna, dengan volume kecil. Tidak ada penyamaran.
- Paling banyak sekitar 5 kali kirim prompt per sesi lewat mode otomatis. Lebih dari itu, pakai mode manual.
- Satu tugas, satu kirim. Tidak ada loop, kirim massal, atau skrip yang berjalan tanpa pengguna.
- Pengguna hadir di percakapan selama mode otomatis berjalan.
- Muncul CAPTCHA, peringatan "aktivitas tidak biasa", atau batas pemakaian: BERHENTI, jangan diakali, beri tahu pengguna, pindah ke mode manual.
- Jangan membuat akun, memakai akun lain, atau mengubah pengaturan akun Google pengguna.
- Volume besar (puluhan dokumen atau prompt) lewat mode manual atau API resmi.

## Mode Otomatis lewat browser (BAWAAN)

Langsung jalan tanpa menawarkan mode manual dulu, selama Claude in Chrome atau browser bawaan tersedia dan skenarionya sepadan (lihat tabel jalur). Satu sesi otomatis bisa makan belasan aksi, jadi untuk satu gambar atau jawaban pendek, serahkan prompt ke pengguna kecuali dia minta otomatis.

1. Buka gemini.google.com (atau notebooklm.google.com). Patuhi batas wajar di atas.
2. Belum login: minta pengguna login sendiri. Jangan pernah mengetik password.
3. Cek model sekali (Neon, Tinggi). Pilih alat di tombol "+": **Buat gambar** untuk gambar (tanpa ini Neon menjawab "hanya menghasilkan teks" dan prompt terbuang), Canvas, atau Deep Research. Pastikan alatnya tercentang sebelum mengirim.
4. Klik kotak input, ketik satu kata uji, lihat screenshot kecil (scale 0.5) bahwa teks masuk, baru ganti dengan prompt lengkap (ctrl+a lalu ketik). Ukuran jendela bisa berubah dan klik bisa meleset. Kirim dengan Enter atau tombol kirim.
5. Pop-up atau iklan: jangan diklik dan jangan tekan Escape, karena Escape membatalkan respons Gemini. Biarkan, atau minta pengguna menutupnya.
6. Tugas lama (deep research): setelah terkirim, berhenti dan minta pengguna menulis "cek". Tugas cepat: tunggu sekali (sekitar 20 detik), lalu satu screenshot kecil atau find untuk "HASIL>>>".
7. Ambil HANYA teks di antara <<<HASIL dan HASIL>>>. Jangan baca seluruh halaman dengan get_page_text.
8. Gambar: secara bawaan jangan diunduh sendiri. Bilang gambarnya ada di tab Gemini dan minta pengguna mengunduh lalu mengirimnya. Unduh otomatis hanya dengan izin eksplisit pengguna untuk file itu, dan butuh akses baca ke folder Downloads-nya.
9. Canvas: berikan link share atau minta pengguna melihat preview sendiri.

Batas: satu kali kirim per tugas, kecuali pengguna minta lagi atau kiriman pertama gagal karena kesalahan Claude sendiri. Gabungkan aksi dalam satu batch bila bisa, screenshot kecil dan jarang. Error atau UI berubah setelah 2 kali coba: berhenti dan pindah ke mode manual.

## Mode Manual (cadangan)

Dipakai kalau browser tidak tersambung, mode otomatis gagal, batas wajar tercapai, atau pengguna memintanya.
1. Claude menulis prompt siap tempel langsung di chat (template di berkas referensi).
2. Pengguna menyalinnya ke Gemini web atau NotebookLM.
3. Pengguna menempelkan balik HANYA blok di antara <<<HASIL dan HASIL>>>.

## Setelah hasil masuk

- Lanjutkan di chat Claude yang sama: analisis, validasi, dan hubungkan ke riset atau tugas pengguna.
- Anggap sebagai bahan jadi: periksa, cari celah, tambal. Jangan ulang eksplorasi dari awal.
- Angka atau klaim untuk naskah ilmiah: cek 1 sampai 2 yang terpenting ke sumber aslinya. Kunci jawaban soal dan sitasi wajib dicek, karena Gemini bisa salah.
- Validasi rutin cukup pakai model Claude yang lebih murah. Model terkuat untuk mencari celah naskah.

## Privasi

Jangan kirim data pribadi, data murid les, atau naskah yang belum terbit ke Gemini kecuali pengguna sudah setuju.
