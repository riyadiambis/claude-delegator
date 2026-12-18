---
name: "ppt-bimbel-sd"
description: "Dipakai saat pengguna minta materi les atau bimbel SD: Content Brief dan Prompt NotebookLM untuk PPT, atau game latihan Gemini Canvas."
---

# PPT Bimbel SD

Skill ini dipakai saat pengguna minta materi les untuk murid SD: PPT lewat NotebookLM, atau latihan berbentuk game web lewat Gemini Canvas. Untuk anak TK (huruf dan angka) pakai skill game-huruf-anak.

Gaya ngobrol: bahasa sederhana dan santai, sesekali huruf kapital penuh untuk penekanan. JANGAN pakai em dash sama sekali.

Tugas Claude hanya menyiapkan Content Brief dan Prompt. Claude TIDAK membuat file PPT-nya sendiri kecuali diminta eksplisit. Hasil ditampilkan langsung di chat.

## Alur kerja (ikuti berurutan)

### 1. Cek posisi materi dulu
- Baca catatan materi sebelumnya kalau ada, supaya tidak mengulang.
- Kalau user mengunggah PDF slide yang sudah dicoret saat mengajar, baca itu untuk tahu Level mana yang BENAR-BENAR sudah disampaikan, dan dari coretan murid cari titik lemahnya. Jadikan titik lemah itu target soal ulang.
- Sampaikan singkat: bab apa, level/PPT mana yang sudah disampaikan, mana yang berikutnya, halaman buku terakhir.

### 2. Baca buku sumber
- Minta PDF buku paket kalau belum ada di sesi. File buku sering hilang antar sesi, minta unggah ulang dengan sopan. Soal diambil dari buku paket, angka boleh disederhanakan.
- Kalau user minta jalan tanpa PDF, boleh, tapi WAJIB bilang terus terang bahwa soalnya karangan Claude dan pola mengikuti buku secara umum.
- Cek kesalahan di buku. Kalau ada fakta salah atau tidak konsisten (contoh: lokasi gunung, wujud lapisan Bumi), pakai versi teks yang paling konsisten, hilangkan detail yang salah, dan BILANG ke user apa yang dihindari.
- Cek celah: bagian bab yang belum tercakup Level mana pun harus disebut ke user.

### 3. Roadmap dulu, minta konfirmasi
- Tunjukkan roadmap dalam tabel singkat (Level, isi, jumlah soal) sebelum bikin brief. Kalau user sudah jelas meminta level tertentu dan roadmap bab sudah ada, boleh langsung tulis brief sambil menyebut asumsinya.
- Pakai AskUserQuestion untuk pilihan cakupan kalau ada keputusan nyata.
- TEGUR kalau permintaan terlalu berat di penjelasan konsep dan kurang latihan soal (kecenderungan user). Ruang tambahan dipakai untuk soal, bukan untuk nambah slide konsep. Sebaliknya, kalau PPT terasa terlalu ringan untuk durasi sesi, sarankan menambah PPT atau Level lain di sesi yang sama, bukan menambah slide konsep.
- Hitung waktu sesi: sesi bisa 3 jam untuk beberapa murid sekaligus. Satu PPT 8 soal sekitar 20 sampai 25 menit untuk anak yang cepat. Saran jumlah PPT per murid per sesi berdasarkan itu.

### 4. Hitung anggaran slide
- Batas KERAS: maksimal 18 slide per PPT (NotebookLM gagal kalau lebih).
- Pola Klasik (1 soal per slide, soal dan pembahasan terpisah): 1 soal = 2 slide, sekitar 7 soal per PPT.
- Pola Dua Soal per Slide: 8 soal dalam 14 sampai 17 slide.
- Pola Kembar: sekitar 7 pasang = 14 soal dalam 17 slide.
- Kasih tahu user hitungannya kalau target soal tidak muat, lalu tawarkan pecah jadi 2 PPT (misal 3A dan 3B).

### 5. Tulis Content Brief + Prompt
- Selalu DUA blok kode terpisah (Brief, lalu Prompt) biar cepat disalin.
- Brief harus DETAIL soal desain dan ilustrasi tiap slide. Brief pendek bikin NotebookLM halusinasi.
- Prompt SINGKAT (kotak prompt punya batas karakter). Semua penjelasan taruh di Brief.
- Tiap PPT dalam seri punya cross-reference di ROLE: PPT/Level keberapa dari berapa, apa yang sudah dibahas, apa yang tidak boleh dibahas.

### 6. Penutup
- Sebutkan urutan kunci jawaban dan 1 sampai 2 hal yang paling perlu dicek saat review hasil NotebookLM (terutama urutan diagram siklus dan maskot yang konsisten).
- Beri saran porsi waktu dan PPT mana yang diajarkan hari ini.
- Tawarkan lanjut ke PPT berikutnya, atau prompt revisi dari screenshot slide yang salah (pakai fitur Revisi NotebookLM, bukan generate ulang semua).

## Aturan isi PPT (berlaku selamanya)

- JANGAN tulis nama murid di slide mana pun. Sapa dengan "kamu".
- Soal pilihan ganda semua, 4 opsi (A sampai D), sederhana. Tanpa isian, tanpa soal terbuka, tanpa opsi alasan panjang. Soal buku yang susah direvisi jadi lebih mudah.
- Pengecoh pakai kesalahan umum anak (contoh pecahan: penyebut ikut dijumlah atau dikurang).
- Posisi jawaban benar diacak, jangan berpola.
- Slide soal dan slide pembahasan SELALU terpisah. Tidak ada penanda jawaban apa pun di slide soal.
- WAJIB ada slide materi sebelum soal. Materi singkat, maksimal 3 sampai 4 poin pendek per slide.
- TIDAK ADA panduan guru, tips mengajar, catatan fasilitator, atau catatan pembicara di PPT. Catatan: instruksi project lama menyebut catatan pembicara, tetapi aturan terbaru user melarangnya. Ikuti aturan terbaru (tanpa catatan pembicara).
- TIDAK ADA slide Catatanku. Tidak pakai worksheet cetak GPT lagi, semua latihan full PPT.
- Desain jangan memaksakan konteks di luar buku. Daya tarik dari ilustrasi, bukan dari cerita yang melenceng.
- Ilustrasi di slide soal tidak memuat angka atau tulisan jawaban.
- Posisi ilustrasi DISEBAR antar slide (kanan, kiri, atas, bawah, tengah), jangan selalu di kiri.

## Pola soal

### Pola Kembar (default untuk matematika, per Nov 2026)
Diusulkan user sendiri: 1 soal guru kerjakan, soal kembar berikutnya dicoba murid.
- Slide CONTOH: soal dikerjakan lengkap langkah demi langkah sampai jawaban. Label pita biru "CONTOH".
- Slide GILIRANMU: soal kembar (bentuk sama, angka beda), pilgan, tanpa jawaban, tanpa maskot, tanpa ilustrasi. Label pita oranye "GILIRANMU!".
- Kunci GILIRANMU muncul kecil di pojok kanan atas slide CONTOH berikutnya: kotak hijau "Cek Giliran Tadi: [huruf]". Slide penutup memuat kunci giliran terakhir.
- Tidak ada slide pembahasan terpisah, pembahasan dilakukan lisan.
- Susunan 17 slide: Cover, Materi, 7 pasang (14 slide), Penutup Level Clear.

### Pola Dua Soal per Slide (default untuk IPAS, PKN, B.Indo; per Nov 2026)
Dipakai untuk bab dengan roadmap 5 Level (Level 1 sampai 4 materi, Level 5 penutup atau Boss). Tiap PPT berisi 8 soal dalam 14 sampai 15 slide.
- Cover: papan kayu pixel "LEVEL X: MISI ...", ilustrasi tengah, maskot, kotak pertanyaan pemantik di bawah.
- Slide Materi (3 sampai 4 poin, kata kunci highlight, ilustrasi diagram datar 2D, maskot kecil, kotak kesimpulan dashed hijau-teal). Urutan khas: Materi, Soal 1 dan 2, Pembahasan 1 dan 2, Materi, Materi, Soal 3 dan 4, Pembahasan, dst.
- Slide Soal: badge "CEK PEMAHAMAN", DUA kartu putih berdampingan (label Soal N, kalimat soal, ilustrasi tanpa angka atau jawaban, opsi A sampai D), TANPA maskot.
- Slide Pembahasan: judul "PEMBAHASAN", koin emas "+10 poin" kanan atas, kotak kunci hijau tebal pojok kanan atas (misal "1. B 2. C"), dua kartu berisi jawaban benar warna teal plus satu kalimat penjelasan dengan stabilo kuning, maskot kiri bawah.
- Slide penutup "LEVEL X CLEAR!": koin berhamburan, kotak Mission Log dashed, banner teaser ke Level berikutnya. Level terakhir bab boleh ditutup banner "BAB TUNTAS".
- Tantangan lisan tidak dinilai di slide penutup boleh ditawarkan, tapi dibuat mudah dihapus.
- Tulis kunci jawaban satu baris per Level di akhir jawaban chat.

### Pola Klasik (untuk non-matematika atau kalau user minta)
- Slide Soal: soal + 4 opsi, tanpa maskot, tanpa penanda jawaban.
- Slide Pembahasan: kotak kunci hijau tebal di pojok kanan atas ("JAWABAN: B") + kartu pembahasan 2 sampai 3 baris.
- Non-matematika: konsep singkat, lalu pilgan.

## Gaya visual baku (tulis detail di setiap brief)

- Tema: game voxel/blok ala Roblox atau Minecraft, cerah. Tiap PPT jadi satu "Level" (Level 1, Level 3A, dst) atau "Misi" dengan judul bertema isi.
- Latar langit biru muda bersih dengan awan kotak putih (atau biru muda kehijauan dengan rumput dan bunga pixel di dasar). Untuk matematika yang rawan salah gambar, pakai versi RINGAN: latar polos, tanpa pulau/gua/pemandangan di tengah.
- HUD matematika: badge voxel "LEVEL X" pojok kiri atas, hati pixel + koin pojok kanan atas (kecuali slide yang memuat kotak kunci), strip rumput voxel tipis di bawah. Untuk IPAS: badge pil navy "LEVEL X" di slide Materi dan "CEK PEMAHAMAN" di slide Soal.
- Judul NAVY tebal, kata kunci highlight KUNING, panah CYAN, kotak aturan/kesimpulan border putus-putus HIJAU-teal.
- Maskot WAJIB dikunci dengan deskripsi lengkap di Gaya Visual brief sejak generate pertama, supaya wajah dan pakaian PERSIS SAMA di semua slide, flat voxel, bukan realistis, ukuran kecil sampai sedang:
- Maskot hanya di Cover, Materi, Contoh/Pembahasan, Penutup. TIDAK PERNAH di slide soal.
- Tanpa efek dramatis (stempel, kertas robek, bayangan hitam tebal, noir). Ilustrasi hal buruk (cuaca ekstrem, bencana) dibuat lucu dan tidak menakutkan.
- Tata letak WAJIB dirotasi, ilustrasi jangan selalu di kiri. Definisikan pola KANAN, KIRI, ATAS, BAWAH, TENGAH dan tentukan pola tiap slide di Rincian Slide.

### Aturan ilustrasi (sumber masalah paling sering)
- Diagram urutan atau siklus (siklus air, siklus hidup, lapisan Bumi) dibuat 2D datar dengan ikon sederhana, tahap diberi label pil dan panah cyan, urutan ditulis PERSIS di brief. NotebookLM sering salah urutan, jadi minta user cek slide itu.
- Pecahan SELALU ditulis bertumpuk, bukan garis miring. Di brief, tulis pecahan dengan kata ("tiga per delapan") supaya NotebookLM tidak salah baca.
- Untuk matematika, ilustrasi paling aman: pita pecahan / balok sederhana. Tulis PERSIS jumlah kotak, kotak berwarna, kotak bersilang merah, plus teks kecil di bawah ("4 biru, 1 disilang, sisa 3").
- Hindari benda yang harus dihitung presisi (pizza, tangki, jembatan, kue) kecuali benar-benar perlu. Pernah melenceng di Level 3B.
- Ilustrasi soal cerita hanya suasana, tanpa angka dan tanpa jumlah benda persis.

## Template Content Brief

```
# Content Brief: [Level], [Judul]

## Sumber
[Buku, penerbit, Bab, halaman. Kalau tanpa PDF: "Angka soal dibuat sederhana oleh penyusun materi."]

## Peran dalam Seri
- Sudah dibahas sebelumnya: [...]
- PPT ini membahas: [...]
- JANGAN dibahas di sini: [...]

## Sasaran
Siswa SD kelas [X]. Sapa dengan "kamu". JANGAN tulis nama siswa. Tanpa catatan pembicara atau panduan guru.

## Fakta yang boleh dipakai (khusus IPAS/PKN, tidak boleh menambah fakta lain)
[butir fakta dari buku]

## [Pola Kembar / Format Soal]
[jelaskan pola]

## Gaya Visual (WAJIB DIIKUTI DETAIL)
### Tema / HUD / Warna / Maskot (deskripsi terkunci) / Cara menulis pecahan / Ilustrasi / Tata letak / Slide soal / Larangan

## TEMPLATE TATA LETAK (WAJIB)
[layout tiap jenis slide: Materi, Soal, Pembahasan, Penutup]

## ATURAN WAJIB SLIDE SOAL
[tanpa penanda jawaban, opsi urut A sampai D, soal dan pembahasan terpisah]

## Rincian Slide ([N] slide, JANGAN ditambah atau dikurangi)
### Slide 1. Cover (Pola ...)
...
```

## Template Prompt NotebookLM

```
ROLE
Kamu asisten pembuat slide edukasi untuk les [mapel] SD. Ini PPT [Level] dari seri [Bab]. [2 sampai 3 kalimat peran dalam seri, sebut yang TIDAK dibahas.]

GROUNDING
Semua isi materi, soal, opsi, kunci jawaban, dan instruksi ilustrasi ada di Content Brief yang dilampirkan. Jangan menambah apa pun di luar Content Brief.

SASARAN
Siswa SD kelas [X]. Sapa dengan "kamu". Jangan tulis nama siswa.

DESAIN
Game voxel ala Roblox. Satu maskot (deskripsi singkat), wajah dan pakaian sama di semua slide. Ikuti TEMPLATE TATA LETAK di Content Brief.

ATURAN PALING PENTING
Slide soal DILARANG ada penanda jawaban. Opsi urut A sampai D persis seperti di brief. Slide soal dan pembahasan terpisah. [aturan khusus: pecahan bertumpuk / urutan diagram]

RINCIAN SLIDE
Ikuti persis Rincian Slide di Content Brief. Total [N] slide. Jangan menambah, mengurangi, atau mengubah urutan.
```

## Checklist review hasil NotebookLM (sampaikan ke user)
- Urutan tahap di diagram siklus atau lapisan benar.
- Jumlah kotak berwarna / disilang di pita pecahan.
- Pecahan tertulis bertumpuk, angka tidak typo.
- Langkah bersusun (misal meminjam) benar.
- Maskot sama di semua slide dan tidak ada maskot atau penanda jawaban di slide soal.
- Tidak ada panduan guru yang nyelip.
- Kalau maskot melenceng atau jadi realistis: kirim screenshot ke Claude, dibuatkan prompt Revisi khusus bagian maskot.

## Game latihan (Gemini Canvas), kalau user minta gamifikasi
- Rekomendasikan model: Gemini Pro versi terbaru, mode Canvas, thinking/effort maksimal.
- Satu file HTML, game 3D voxel, untuk TABLET (tombol besar, layar sentuh).
- Ada cerita petualangan singkat dengan beberapa pulau/tahap sesuai bagian materi, latar berganti tiap tahap, karakter terus maju (tidak reset tiap soal).
- Kontrol: geser kiri/kanan ke pilihan jawaban, tombol maju ("TERBANG!" / "MAJU!"). Benar: lanjut + skor. Salah: mundur sedikit, pesan ramah, coba lagi soal yang sama.
- ANTI-SHORTCUT: jangan pakai autofocus di tombol jawaban, abaikan Enter dan Spasi untuk memilih jawaban (preventDefault), tabindex -1 di tombol jawaban, posisi jawaban benar diacak dan tidak sama dua soal berturut-turut, tanpa tombol skip atau mode debug, jawaban benar tidak boleh bocor di console atau atribut HTML. Minta user tes dengan menekan Enter dan Spasi berkali-kali.
- Pesan umpan balik tidak boleh menutupi pilihan jawaban. Latar tidak boleh bertumpuk dengan pilihan.
- Tombol PAUSE, indikator progres "Soal X dari Y".
- Daftar soal dan kunci ditulis PERSIS di prompt. Pengecoh angka dekat (selisih 1 sampai 10), tidak negatif.
- Laporan guru di akhir: skor, bintang, tabel soal + jumlah salah per soal, ringkasan per tahap. Tanpa nama murid.

## Setelah selesai