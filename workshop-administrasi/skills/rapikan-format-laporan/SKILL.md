---
name: rapikan-format-laporan
description: "Dipakai saat pengguna minta merapikan format laporan/proposal/KTI/makalah (.docx) apa pun: struktur bab, caption tabel/gambar + sumber, grafik dari data tabel, daftar isi bernomor, nomor halaman per bagian."
---

# Rapikan Format Laporan (semua jenis dokumen akademis)

Berlaku untuk: laporan praktikum, laporan tugas/proyek, proposal lomba/business plan, KTI/LKTI, makalah, laporan pengabdian, laporan magang. Prinsip utama: ISI TIDAK DIUBAH. Yang dirapikan hanya struktur, format, gambar, dan kelengkapan akademis.

Catatan lingkungan: langkah yang menjalankan Python, LibreOffice, atau pdftoppm butuh agent yang bisa menjalankan perintah (Antigravity, Gemini CLI). Kalau dipakai di Gemini web/Gem yang tidak bisa menjalankan perintah, tetap ikuti aturan formatnya, lalu berikan kode Python grafik untuk dijalankan pengguna sendiri (misal di Colab) dan minta dia cek nomor halaman setelah buka di Word.

## Urutan prioritas aturan
1. Panduan/juknis/template resmi dari kampus, dosen, atau panitia (kalau diberi file atau link, baca dulu dan ikuti).
2. Format dokumen contoh yang dilampirkan.
3. Default di skill ini.
Kalau panduan bertentangan dengan default, panduan yang menang. Kalau tidak ada panduan, pakai default dan sebutkan di laporan akhir.

## Aturan inti
- Jangan menulis ulang paragraf isi. Boleh: perbaiki salah ketik, gabungkan paragraf yatim satu kalimat, rapikan istilah yang tidak konsisten. Sebutkan perubahan kecil ini di laporan akhir.
- Jangan tambahkan em dash (tanda garis panjang). Pakai titik dua, koma, atau tanda hubung biasa.
- Isi identitas penulis (nama, NIM, prodi, kampus) dari data yang diberikan pengguna. Data yang belum ada tetap placeholder [..].
- Gambar yang sudah ada di draf (logo, maskot, mockup, screenshot) dipakai ulang apa adanya, jangan diganti atau digambar ulang.
- Output tetap .docx, lalu render ke PDF dan cek visual tiap halaman.

## Langkah kerja

### 1. Baca dan petakan
- `pandoc file.docx -t plain` untuk isi; unzip untuk cek `sectPr`, style, margin, folder `word/media`.
- Tentukan jenis dokumen dan susunan bagiannya (lihat "Susunan per jenis dokumen").
- Catat semua: heading, tabel, gambar, kode program, rumus, placeholder, rujukan silang ("lihat Lampiran 2", "tabel di bawah"), dan kalimat seperti "grafik disiapkan terpisah/menyusul".

### 2. Halaman sampul
- Judul kapital tebal tengah, jenis dokumen (LAPORAN PRAKTIKUM / PROPOSAL / dll.), logo kampus, "Disusun oleh:" + nama dan NIM tiap anggota (satu baris per orang: `Nama (NIM. xxx)`), lalu prodi/fakultas, UNIVERSITAS MULAWARMAN, SAMARINDA, tahun (baris rapat pakai line break).
- Laporan praktikum: tambahkan nama asisten/dosen jika ada di draf.
- Sampul tanpa nomor halaman.

### 3. Bagian awal (nomor romawi kecil: i, ii, iii)
Urutan umum (pakai yang ada di dokumen/panduan saja): Lembar Pengesahan/Pernyataan, Kata Pengantar, Daftar Isi, Daftar Tabel, Daftar Gambar, Daftar Lampiran (opsional), Abstrak/Executive Summary.
- Data identitas di lembar pengesahan/pernyataan: tabel tanpa garis 3 kolom (Label tebal | : | Isi).
- Blok tanda tangan rata kanan, satu paragraf dengan line break: tempat-tanggal, jabatan, keterangan meterai (jika perlu, miring), nama tebal, NIM/NIP.
- Daftar Isi/Tabel/Gambar manual dengan tab kanan bertitik (right, leader dot, di batas margin kanan), nomor halaman NYATA dari hasil render. Entri bab tebal, subbab diindent. Jangan masukkan Halaman Sampul.
- Tiap bagian mulai halaman baru.

### 4. Badan dokumen (nomor arab mulai 1)
- Section break baru, nomor halaman mulai 1, field PAGE di footer (tengah atau kanan bawah, ikuti panduan).
- Judul bab dua baris tengah: `BAB I` / `PENDAHULUAN` (tanpa titik setelah romawi), style Heading 1, Times New Roman 14 pt tebal. Subbab style Heading 2 (12 pt tebal, rata kiri, penomoran 1.1, 1.1.1). Wajib pakai style Heading agar navigasi Word jalan.
- Default teks: Times New Roman 12, spasi 1,5, justify, indent baris pertama 1,25 cm. Kertas A4, margin kiri 4 cm, atas/kanan/bawah 3 cm.
- Daftar bernomor/berbutir: indent gantung rapi, konsisten satu gaya.
- Istilah asing miring (italic) secara konsisten.

### 5. Tabel
Untuk SETIAP tabel:
1. Dirujuk di teks sebelum tabel ("... disajikan pada Tabel 2.1."). Ganti rujukan kabur seperti "tabel berikut/di bawah" jadi nomor.
2. Caption DI ATAS tabel, style Caption: `Tabel <bab>.<urut>` tebal + judul deskriptif. Lampiran pakai `Tabel L.1`.
3. Baris `Sumber: ... (tahun).` di bawah tabel, 9-10 pt miring. Data buatan sendiri: "Sumber: Hasil pengolahan data (2026)." atau "Sumber: Analisis internal Tim ... (2026)."
4. Gaya: garis tipis, header shading abu muda (E8ECEF) tebal, baris belang opsional (F3F5F7), isi 10-11 pt spasi 1, angka rata kanan, No dan centang tengah, lebar kolom proporsional, header diulang jika tabel pindah halaman.
5. Lengkapi baris total yang bolong; tabel tanpa nomor diberi nomor dan nomor berikutnya disesuaikan.

### 6. Gambar dan grafik
Gambar yang sudah ada:
- Tengah, lebar wajar (maskot/logo sekitar 5-7 cm, screenshot/mockup sampai lebar penuh teks).
- Dirujuk di teks ("... ditampilkan pada Gambar L.2.").
- Caption DI BAWAH gambar: `Gambar <bab>.<urut>` tebal + judul deskriptif. Contoh: "Gambar L.2 Maskot Si Tunggal: Identitas Visual dan Pemandu Antarmuka Satunggal.AI".
- Baris `Sumber: ...` di bawah caption (misal "Sumber: Aset merek internal Tim ... (2026)." atau "Sumber: Dokumentasi pribadi (2026).").
- Masukkan ke Daftar Gambar.

Grafik baru dari data tabel:
- Buat grafik kalau draf bilang grafik "disiapkan terpisah/menyusul", atau ada tabel data deret waktu/perbandingan penting yang belum punya grafik (contoh: arus kas bulanan, hasil uji/akurasi model, hasil kuesioner).
- Data grafik HARUS diambil persis dari tabel di dokumen, jangan mengarang angka.
- Pakai matplotlib: font serif, judul panel tebal, label sumbu dan satuan jelas (format ribuan Rupiah untuk uang), legenda, grid tipis, DPI 200, lebar penuh area teks.
- Contoh grafik keuangan (dari kasus Satunggal.AI):
  - Panel A: garis pendapatan vs biaya operasional per bulan, anotasi titik impas (bulan pertama arus kas positif).
  - Panel B: batang arus kas bersih (merah negatif, hijau positif) + garis kas kumulatif di sumbu kedua.
- Sisipkan tepat di bawah tabel sumber datanya, beri caption Gambar di bawahnya dan baris "Sumber: Olah data <nama tabel> (tahun)."
- Simpan juga kode Python grafiknya supaya bisa dijalankan ulang kalau angka berubah.

Kode program dan rumus:
- Kode program: font monospace (Consolas/Courier New 10 pt), spasi 1, dalam kotak/tabel 1 sel berlatar abu muda, diberi caption `Kode <bab>.<urut>` (atau ikuti panduan modul). Jangan ubah isi kode.
- Screenshot output program diberi caption Gambar seperti biasa.
- Rumus: tengah, nomor rumus di kanan `(1)` atau `(3.1)`.

### 7. Lampiran
- Judul dua baris: `LAMPIRAN 1` / `JUDUL KAPITAL`, tiap lampiran halaman baru.
- Hapus lampiran yang dobel dengan bagian depan (misal "Lampiran: Daftar Tabel"), nomori ulang, perbarui semua rujukan silang di teks.
- Tabel dan gambar lampiran pakai nomor L.1, L.2.
- Biodata: tabel tanpa garis Label | : | Isi.

### 8. Daftar Pustaka
- Default APA 7 (atau gaya yang diminta panduan, misal IEEE untuk laporan teknik). Konsisten satu gaya.
- APA: "&" antarpenulis, "(4th ed.)", judul buku/laporan miring, urut alfabet, indent gantung 1,25 cm, URL dan tanggal akses lengkap.
- Cocokkan sitasi di teks dengan daftar pustaka; laporkan yang tidak berpasangan (jangan mengarang referensi).

### 9. Pengecekan akhir (wajib)
1. Render PDF (`soffice --headless --convert-to pdf`) lalu gambar per halaman (`pdftoppm`), lihat semuanya.
2. Samakan nomor halaman Daftar Isi/Tabel/Gambar dengan hasil render; kalau beda, perbaiki dan render ulang.
3. Cek: sampul tanpa nomor, depan romawi, badan mulai 1; tidak ada judul nyangkut di bawah halaman, halaman kosong, gambar pecah/terlalu besar, atau tabel terpotong aneh.
4. Angka di grafik sama dengan angka di tabel.
5. Diff teks isi draf vs hasil: isi paragraf sama.
6. Tidak ada em dash baru dan tidak ada nickname.

## Susunan per jenis dokumen (default jika tidak ada panduan)
- Laporan praktikum: Sampul, (Lembar Pengesahan), Kata Pengantar, Daftar Isi/Tabel/Gambar, BAB I Pendahuluan (latar belakang, tujuan), BAB II Dasar Teori, BAB III Langkah Kerja/Implementasi, BAB IV Hasil dan Pembahasan, BAB V Penutup (kesimpulan, saran), Daftar Pustaka, Lampiran.
- Proposal lomba/business plan: ikuti juknis lomba; susunan bab dari draf dipertahankan.
- KTI/LKTI/jurnal pengabdian: ikuti template panitia/jurnal; jika templatenya file .docx, tempel isi ke template itu, bukan sebaliknya.
- Makalah tugas: Sampul, Kata Pengantar, Daftar Isi, BAB I Pendahuluan, BAB II Pembahasan, BAB III Penutup, Daftar Pustaka.

## Laporan ke pengguna
Singkat dan santai: kirim file hasil, lalu daftar perubahan per kategori (sampul, halaman, tabel, gambar/grafik baru, lampiran, pustaka, perbaikan kecil isi), aturan mana yang pakai default karena tidak ada panduan, dan placeholder yang masih harus diisi manual.
