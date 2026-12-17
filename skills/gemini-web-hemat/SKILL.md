---
name: gemini-web-hemat
description: Lempar tugas ke Gemini WEB atau NotebookLM lewat browser atau salin-tempel, lalu bawa hanya ringkasannya ke Claude. Pakai untuk deep research, tanya jawab bersumber atas kumpulan paper, ekstrak dokumen scan atau panjang jadi MD, gambar/ilustrasi, Gemini Canvas, brainstorm ide, bank soal, dan draf naskah. Bukan untuk mengubah berkas repo (itu gemini-eksekutor).
---

# Gemini Web Hemat

Claude = penyusun prompt, analis, dan validator. Gemini web = mesin pekerjaan panjang.
Yang masuk ke Claude hanya ringkasan, bukan seluruh proses di Gemini.

## Pembagian dengan skill lain (jangan tumpang tindih)

| Skill | Jalur | Untuk |
|---|---|---|
| `gemini-web-hemat` (ini) | Gemini web di browser, atau salin-tempel | Riset, gambar, Canvas, ide, teks panjang. Tidak menyentuh berkas repo. |
| `gemini-eksekutor` | CLI `agy` di terminal | Menulis/mengubah kode dan berkas repo, audit kode baca-saja. |
| `atur-model` | Model dan effort Claude | Memilih Opus/Sonnet/Haiku dan kapan melempar ke salah satu jalur Gemini. |

Aturan cepat: hasilnya berupa perubahan berkas di repo, pakai `gemini-eksekutor`. Hasilnya berupa pengetahuan, ide, gambar, atau preview, pakai skill ini.

## Model dan effort Gemini web

Selalu pilih model **Neon** dengan effort/thinking **paling tinggi (High)**. Kalau pilihan itu tidak muncul, pakai model terkuat yang tersedia dan sebutkan ke pengguna.

## Kapan Claude menyarankan lempar ke Gemini web

Sarankan dalam satu kalimat, jangan langsung jalan tanpa persetujuan:
- Riset: deep research; membaca 5 sampai 10 PDF paper jadi tabel ringkas (metode, data, hasil, kelemahan); cek tata bahasa dan parafrase naskah.
- Naskah: draf pertama dan revisi bolak-balik di Gemini; versi yang sudah lumayan dibawa ke Claude untuk review dan cari celah.
- Bimbel: bank soal per bab (Claude cek beberapa sampel dan kunci jawaban), ilustrasi untuk PPT dan worksheet, prototipe game belajar di Canvas.
- Konten: naskah, storyboard, dan gambar Ofi Stories; Claude cukup memberi masukan cerita.
- Bahasa: latihan percakapan atau kuis Jepang dan Inggris di Gemini Live.
- Lamaran kerja: riset perusahaan dan draf surat di Gemini, Claude memoles versi akhir.

Jangan dipakai untuk pertanyaan singkat, hal yang bisa Claude jawab langsung, atau tugas yang hasilnya harus dibaca utuh dan panjang di Claude.

## Dokumen: lewat Gemini dulu atau langsung ke Claude?

Lempar ke Gemini (hasil berupa MD ringkas):
- PDF hasil scan, slide, atau dokumen penuh gambar (Claude membacanya sebagai gambar, mahal per halaman).
- Dokumen panjang yang dibutuhkan sebagiannya saja (misalnya bagian metode dan tabel hasil dari beberapa paper).

Kirim langsung ke Claude:
- Dokumen teks biasa yang pendek (versi MD utuh hampir sama panjangnya, jadi tidak hemat).
- Gambar yang detailnya penting: grafik berangka, tabel data, screenshot error, desain. Deskripsi teks bisa salah baca.
- Dokumen yang akan diedit (misalnya Word dengan sitasi Mendeley): Claude butuh file aslinya.

Aturan singkat: butuh ringkasan atau sebagian, lewat Gemini. Butuh ketepatan atau file asli, langsung ke Claude.
Tabel angka dari Gemini yang akan dipakai di naskah: sertakan screenshot tabel aslinya supaya 1 sampai 2 angka penting bisa dicocokkan.

## NotebookLM (notebooklm.google.com)

Pakai NotebookLM saat sumbernya tetap dan akan ditanya berulang kali, misalnya kumpulan paper satu riset atau bab buku materi les.
- Pengguna yang membuat notebook dan mengunggah sumbernya. Claude tidak mengunggah file pribadi pengguna.
- Claude menyusun pertanyaan; jawaban NotebookLM bersitasi ke sumber, jadi lebih aman dari halusinasi.
- Minta jawaban singkat dengan nomor sitasi, lalu Claude menganalisis dan mencari celah.
- Satu notebook untuk satu topik riset, supaya jawabannya tidak tercampur.
- Untuk materi bimbel, alur PPT lewat NotebookLM yang sudah ada tetap dipakai; skill ini hanya untuk tanya jawab dan ekstrak isi.

## Batas wajar otomatisasi (wajib)

Otomatisasi berjalan terbuka di akun pengguna, dengan volume kecil. Tidak ada penyamaran.
- Paling banyak sekitar 5 kali kirim prompt per sesi lewat mode otomatis. Lebih dari itu, pakai mode manual.
- Satu tugas, satu kirim. Tidak ada loop otomatis, tidak ada kirim massal, tidak ada skrip yang berjalan tanpa pengguna.
- Pengguna hadir di percakapan selama mode otomatis berjalan.
- Kalau muncul CAPTCHA, peringatan "aktivitas tidak biasa", atau batas pemakaian: BERHENTI, jangan coba menyelesaikan atau mengakalinya, beri tahu pengguna, dan pindah ke mode manual.
- Jangan membuat akun, jangan memakai akun lain, dan jangan mengubah pengaturan akun Google pengguna.
- Volume besar (puluhan dokumen atau prompt) selalu lewat mode manual atau lewat API resmi, bukan otomatisasi browser.

## Prompt otomatis dari percakapan

Prompt disusun Claude dari isi percakapan dan catatan yang relevan, jadi pengguna tidak menulis ulang konteks. Bagian KONTEKS seringkas mungkin.

## Pilih mode

### Mode Otomatis lewat browser (BAWAAN)
Langsung jalan tanpa menawarkan mode manual dulu, selama Claude in Chrome atau browser bawaan tersedia.
1. Buka gemini.google.com (atau notebooklm.google.com) di Claude in Chrome, atau browser bawaan kalau Chrome tidak tersedia. Patuhi "Batas wajar otomatisasi" di atas.
2. Kalau belum login, minta pengguna login sendiri. Jangan pernah mengetik password.
3. Pilih model Neon dengan effort High, pilih mode yang sesuai (Deep Research, Canvas, atau buat gambar), ketik prompt, kirim.
4. Tugas lama seperti deep research: setelah prompt terkirim, berhenti dan minta pengguna menulis "cek" kalau Gemini sudah selesai. Jangan menunggu atau mengecek berulang. Tugas cepat: cek sekali pakai find untuk teks "HASIL>>>", bukan screenshot.
5. Ambil HANYA teks di antara <<<HASIL dan HASIL>>> (misalnya javascript yang memotong teks halaman di antara dua penanda). Jangan baca seluruh halaman dengan get_page_text.
6. Gambar: jangan diunduh. Bilang gambarnya ada di tab Gemini. Screenshot kecil (scale 0.5) hanya kalau perlu dilihat.
7. Canvas: berikan link share atau minta pengguna melihat preview sendiri. Jangan membaca seluruh kodenya kecuali diminta.

Batas mode otomatis: satu kali kirim per tugas, kecuali pengguna minta lagi. Kalau error atau UI Gemini berubah setelah 2 kali coba, berhenti dan pindah ke mode manual.

### Mode Manual (cadangan)
Dipakai hanya kalau browser tidak tersambung, mode otomatis gagal, batas wajar sudah tercapai, atau pengguna memintanya.
1. Claude menulis prompt siap tempel (template di bawah) langsung di chat.
2. Pengguna menyalinnya ke Gemini web atau NotebookLM.
3. Pengguna menempelkan balik HANYA blok di antara <<<HASIL dan HASIL>>>.

## Template prompt ke Gemini

```
[TUJUAN] (satu kalimat: untuk apa hasil ini)
[KONTEKS] (ringkas, maksimal 5 baris)
[TUGAS] (apa yang harus dikerjakan)
[FORMAT]
Kerjakan selengkapnya di sini.
Di akhir, tulis ringkasan maksimal 300 kata di antara penanda <<<HASIL dan HASIL>>>, berisi:
1. Temuan atau ide utama
2. Angka atau data penting beserta link sumbernya
3. Hal yang masih belum pasti
```

Deep research: minta sumber berupa link asli. Ide riset: minta 3 sampai 5 opsi dengan kelebihan dan risikonya.

## Setelah hasil masuk

- Lanjutkan di chat Claude yang sama: analisis, validasi, dan hubungkan ke riset atau tugas pengguna.
- Anggap sebagai bahan jadi: periksa, cari celah, dan tambal. Jangan ulang eksplorasi dari awal.
- Angka atau klaim untuk naskah ilmiah: cek 1 sampai 2 yang terpenting ke sumber aslinya. Kunci jawaban soal dan sitasi juga wajib dicek, karena Gemini bisa salah.

## Privasi

Jangan kirim data pribadi, data murid les, atau naskah yang belum terbit ke Gemini kecuali pengguna sudah setuju.
