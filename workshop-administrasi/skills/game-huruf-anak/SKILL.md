---
name: game-huruf-anak
description: "Dipakai saat pengguna minta game web atau materi huruf dan angka untuk anak TK: prompt Gemini Canvas game huruf berbasis suara tanpa jalan pintas jawaban."
---

# Game Huruf untuk Anak TK

Prompt ditampilkan di chat dalam satu blok kode. Rekomendasi: Gemini Pro di Canvas.

## Langkah
1. Tanyakan huruf yang sudah dikenal anak dan tema atau karakter favoritnya.
2. Tulis satu prompt sekali jalan untuk Gemini Canvas (satu file HTML, tanpa library atau gambar eksternal, emoji untuk gambar benda).
3. Beri dua tes sebelum dipakai: tekan Enter dan Spasi berkali-kali di layar soal (tidak boleh ada jawaban terpilih), dan dengarkan bunyi b, s, d (harus bunyi huruf, bukan nama huruf).
4. Tanya satu hal: tema sudah cocok atau mau diganti.

## Aturan wajib prompt
- Anti jalan pintas: tanpa autofocus di tombol jawaban, abaikan Enter dan Spasi di layar soal, posisi jawaban benar diacak, tanpa tombol skip atau debug, jawaban tidak bocor di console.
- Bantuan satu-satunya: tombol "Dengar lagi".
- Berbasis suara: Web Speech API id-ID, rate sekitar 0.8, fallback teks. Ucapkan bunyi huruf, bukan nama huruf.
- Tanpa nyawa, game over, timer, atau hukuman. Salah: karakter menggeleng pelan, coba lagi.
- Tombol minimal 96px, huruf besar, teks sedikit.
- Pengaturan guru di layar awal: jumlah soal per tahap, centang tahap aktif.
- Tahap: (1) dengar bunyi lalu pilih huruf, (2) huruf awal dari emoji benda, (3) suku kata dengan pengecoh mirip, (4) susun kata dari huruf acak plus pengecoh.
- Hanya pakai huruf yang sudah dikenal anak. Akhir: layar bintang dan tombol Main Lagi.
- Kode satu file rapi, daftar soal dalam array.
