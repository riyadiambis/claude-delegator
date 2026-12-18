---
name: "ppt-presentasi-visual"
description: "Gunakan saat pengguna minta bikin PPT presentasi kuliah/profesional (tugas bab buku, seminar, laporan) lewat NotebookLM: hasilkan Content Brief visual-first + prompt NotebookLM."
---

# PPT Presentasi Visual (NotebookLM)

Skill ini untuk presentasi AKADEMIK / PROFESIONAL (di depan dosen, kelas, seminar, rapat). Bukan untuk materi bimbel anak (itu pakai skill bimbel tersendiri). Tugas Claude: baca sumber, susun **Content Brief** + **Prompt NotebookLM**. Claude TIDAK membuat file PPT sendiri kecuali diminta.

Standar kualitas acuan: deck "Advanced Machine Learning" (Bab 7 Data Science), ilustrasi isometrik berwarna besar, warna aksen per bagian, teks tipis, formal.

## Alur kerja

1. **Baca sumber dulu sampai tuntas.** Kalau sumbernya buku tebal, cari bab yang diminta (pdftotext + grep judul bab), baca seluruh isinya, lalu potong halaman bab itu saja jadi PDF terpisah (qpdf) dan kirim ke user supaya NotebookLM fokus.
2. **Kalau ada PPT/draft teman sebagai pembanding**, cek: klaim/angka/nama perusahaan yang TIDAK ada di sumber (tandai sebagai rawan ditanya dosen), materi sumber yang terlewat, typo.
3. **Cek kejanggalan di sumber** (misal paragraf salah tempel) dan tulis catatan di brief.
4. Jelaskan isi bab secara singkat di chat (bahasa sederhana), lalu berikan Content Brief + Prompt.
5. Kalau info penting belum jelas (durasi, jumlah slide, audiens), pakai default di bawah dan sebutkan asumsinya; jangan menahan pekerjaan.

## Default

- Audiens dosen + kelas, nada FORMAL. **Tanpa kuis, tanpa pertanyaan interaktif, tanpa kalimat santai** (kuis cuma untuk bimbel).
- Durasi 25-30 menit, sekitar 20-23 slide.
- Struktur: Judul → Pendahuluan/perbandingan → Ruang Lingkup → isi per sub-bab (1-2 slide tiap sub-bab) → Kesimpulan (tabel sintesis) → Referensi → Penutup "Terima Kasih, Sesi Tanya Jawab".
- Slide judul punya placeholder: [Nama Kelompok] · [Mata Kuliah] · [Tanggal].
- Bahasa Indonesia baku, istilah teknis tetap bahasa Inggris.

## Aturan visual (inti kualitas)

- **Visual-first:** ilustrasi sekitar 60% area slide, teks maksimal 40%.
- **Teks:** maksimal 3 poin per slide, tiap poin sekitar 10 kata. Penjelasan detail pindah ke lisan/naskah presenter.
- **Gaya ilustrasi:** colorful flat isometric illustration, gradasi lembut, detail kaya, glow halus, profesional (bukan kartun anak).
- **Warna:** latar putih/off-white, headline navy tebal. Tiap BAGIAN materi punya warna aksen sendiri, contoh: biru-cyan, ungu-magenta, oranye-coral, hijau-teal. Slide judul/penutup gradasi navy ke ungu tua. Kuning untuk highlight kata kunci.
- **Label pil** berwarna bagian di pojok kanan atas tiap slide materi (nama bagian, misal "Fondasi Deep Learning").
- Label teks di dalam ilustrasi maksimal 1-2 kata.
- DILARANG: paragraf, foto orang asli, logo perusahaan, emoji, maskot, clipart, efek dramatis.

## Cara menulis prompt ilustrasi per slide

Tiap slide WAJIB punya baris "Ilustrasi:" yang detail: objek utama sebagai metafora konsep, komposisi (kiri ke kanan / bertingkat / siklus), warna sesuai bagian, dan label pendek. Ubah konsep abstrak jadi objek fisik isometrik. Contoh yang terbukti berhasil:

- Proses training: lanskap lembah (loss surface) dengan bola bercahaya menuruni lereng + cincin siklus 4 tahap.
- Pipeline/arsitektur: tumpukan lembar 3D dari kiri ke kanan, makin kecil, berakhir di label output.
- Data berurutan: rantai sel seperti gerbong dengan pita cahaya mengalir antar sel.
- Attention/fokus: sinar spotlight kuning ke satu elemen.
- Transfer: dua platform dihubungkan jembatan cahaya yang membawa balok pengetahuan.
- Dua komponen bersaing: dua mesin berhadapan dengan lampu indikator dan panah umpan balik.
- Belajar dari interaksi: labirin isometrik + robot + bintang di pintu keluar + siklus panah.
- Black box: kotak hitam bercahaya disorot kaca pembesar raksasa.
- Etika/prinsip: bangunan berpilar dengan atap bertuliskan prinsip utama.
- Daftar tantangan: grid 6 ikon isometrik di atas alas bulat.
- Ruang lingkup: kartu-kartu tersusun seperti roadmap yang naik.
- Studi kasus: tumpukan kartu/tangga berwarna, tiap kartu 1 baris + ikon.

## Format output (tulis langsung di chat)

Dua blok kode terpisah supaya bisa di-copy:

**Blok 1: CONTENT BRIEF**, berisi:
- SUMBER (sitasi + halaman + catatan kejanggalan sumber)
- KONTEKS (audiens, nada formal, slide minim teks karena dijelaskan lisan)
- SASARAN (2-3 kemampuan audiens)
- GAYA VISUAL (aturan di atas + pembagian warna per nomor slide)
- TEMPLATE TATA LETAK (WAJIB): Slide Judul/Penutup (gradasi navy-ungu, teks putih, ilustrasi besar kanan); Slide Materi (headline navy + garis aksen, teks maks 3 poin kolom kiri sekitar 35%, ilustrasi kanan sekitar 65%, label pil kanan atas); Slide Tabel (header warna bagian, ikon berwarna tiap baris)
- ATURAN WAJIB: hanya isi sumber, dilarang menambah angka/statistik/nama perusahaan/produk di luar sumber; poin maks sekitar 10 kata
- RINCIAN SLIDE bernomor: Headline, Poin (maks 3), Ilustrasi (detail)

**Blok 2: PROMPT NOTEBOOKLM**, ringkas karena kotak prompt terbatas: ROLE (jumlah slide, audiens, bahasa), GROUNDING, DESAIN (visual-first, gaya isometrik, warna per rentang slide, larangan), RINCIAN SLIDE ("Ikuti TEMPLATE TATA LETAK dan Rincian Slide 1-N di Content Brief PERSIS"). Jangan ulang rincian slide di prompt.

Instruksi pakai untuk user: upload PDF bab + Content Brief (sebagai teks) ke NotebookLM, lalu Slide Deck dan tempel prompt.

## Cek setelah generate (ingatkan user)

- NotebookLM kadang menambah poin/klaim sendiri yang tidak ada di brief (misal kalimat generik di slide studi kasus): hapus kalau tidak ada di sumber.
- Angka atau nama perusahaan yang muncul tiba-tiba.
- Label diagram yang typo/ngaco, teks bahasa campur.
- Warna bagian konsisten, label pil benar.
- Slide Referensi tidak hilang.

## Tindak lanjut yang ditawarkan

Karena teks di slide tipis, tawarkan **naskah presenter per slide** (formal, sesuai isi sumber) supaya user siap ditanya dosen.