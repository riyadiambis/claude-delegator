# Claude × Gemini Tandem

**Claude thinks, Gemini does the heavy lifting.** Three Claude skills that cut token use by routing work to the right engine: the right Claude model for judgment, Gemini CLI for bulk code changes, and Gemini web for deep research, images and previews.

**Claude berpikir, Gemini mengerjakan yang berat.** Tiga skill Claude untuk hemat token dengan mengarahkan tiap pekerjaan ke mesin yang tepat: model Claude yang pas untuk menilai, Gemini CLI untuk perubahan kode massal, dan Gemini web untuk deep research, gambar, dan preview.

> Skill text is written in Bahasa Indonesia. Claude reads it fine in any language. / Isi skill berbahasa Indonesia.

## Why / Kenapa

Every token Claude spends reading long output, looping builds or browsing dozens of sources is a token not spent on judgment. This kit keeps Claude's context small: Claude plans, writes the prompt, and checks a short report. The long work happens elsewhere.

Setiap token yang Claude habiskan untuk membaca keluaran panjang, mengulang build, atau menjelajah puluhan sumber adalah token yang tidak dipakai untuk menilai. Kit ini menjaga konteks Claude tetap kecil: Claude merencanakan, menulis prompt, dan memeriksa laporan singkat. Pekerjaan panjangnya terjadi di tempat lain.

## How it routes / Cara membagi kerja

```mermaid
flowchart TD
    T[Task / Tugas] --> Q{What kind? / Jenis apa?}
    Q -->|1-3 steps / langkah| C[Claude does it / Claude kerjakan langsung]
    Q -->|Hard judgment / Penilaian sulit| M[atur-model: Opus/Sonnet/Haiku + effort]
    Q -->|Many files, code / Banyak berkas, kode| E[gemini-eksekutor: Gemini CLI agy]
    Q -->|Research, images, Canvas, ideas / Riset, gambar, ide| W[gemini-web-hemat: Gemini web]
    E --> R[Short report / Laporan singkat]
    W --> R
    R --> V[Claude validates / Claude memvalidasi]
```

## Skills

| Skill | Engine | EN | ID |
|---|---|---|---|
| `atur-model` | Claude | Pick Opus, Sonnet or Haiku and the effort level per job; decide when to hand off to a subagent or to Gemini. | Pilih Opus, Sonnet, atau Haiku dan level effort per pekerjaan; tentukan kapan pindah ke subagent atau Gemini. |
| `gemini-eksekutor` | Gemini CLI (`agy`) | Delegate repetitive file and code work, then verify with one cheap command (report, changed files, analyzer, tests). | Delegasikan kerja berkas dan kode yang repetitif, lalu cek dengan satu perintah murah (laporan, berkas berubah, analisis, tes). |
| `gemini-web-hemat` | Gemini web + NotebookLM | Deep research, source-grounded Q&A over your papers (NotebookLM), turning scanned or long documents into short Markdown, images, Canvas previews, brainstorming and drafts. Polite automation limits built in. Only a summary block (`<<<HASIL ... HASIL>>>`) comes back to Claude. | Deep research, tanya jawab bersumber atas paper-mu (NotebookLM), mengubah dokumen scan atau panjang jadi Markdown singkat, gambar, preview Canvas, brainstorm, dan draf. Sudah ada batas wajar otomatisasi. Hanya blok ringkasan (`<<<HASIL ... HASIL>>>`) yang kembali ke Claude. |

No overlap / Tidak tumpang tindih: output is a **file change in the repo**, use `gemini-eksekutor`. Output is **knowledge, ideas, images or a preview**, use `gemini-web-hemat`. / Hasilnya **perubahan berkas di repo**, pakai `gemini-eksekutor`. Hasilnya **pengetahuan, ide, gambar, atau preview**, pakai `gemini-web-hemat`.

## Install / Pasang

**Claude Code**

```bash
git clone https://github.com/riyadiambis/claude-gemini-tandem.git
cp -r claude-gemini-tandem/skills/* ~/.claude/skills/      # all projects / semua proyek
# or / atau: cp -r claude-gemini-tandem/skills/* <project>/.claude/skills/
```

Restart Claude Code. / Mulai ulang Claude Code.

Optional setting / Pengaturan opsional (`~/.claude/settings.json`):

```json
{ "model": "opusplan", "effortLevel": "medium" }
```

**Claude app (web/desktop)**: `gemini-web-hemat` also works as a regular Claude skill. Upload its folder as a skill in your Claude settings. / `gemini-web-hemat` juga bisa dipakai sebagai skill di aplikasi Claude. Unggah foldernya sebagai skill di pengaturan Claude.

## Requirements / Kebutuhan

- `gemini-eksekutor`: Antigravity CLI (`agy`) installed and signed in. Check models with `agy models`. The "Catatan lingkungan" section holds Windows examples; adjust paths. / CLI Antigravity (`agy`) terpasang dan sudah login. Sesuaikan path di bagian "Catatan lingkungan".
- `gemini-web-hemat`: a Gemini account. Automatic mode (default) needs Claude in Chrome (or the Claude desktop built-in browser) with you signed in to Gemini; manual copy-paste is the fallback. / Akun Gemini. Mode otomatis (bawaan) butuh Claude in Chrome (atau browser bawaan Claude desktop) dan kamu sudah login ke Gemini; salin-tempel manual jadi cadangan.

## Limits / Batas

**EN** · A skill is guidance text; it cannot switch the running session's model. Real switching only comes from `opusplan` in settings, `/model` and `/effort` typed by you, the `model`/`effort` parameters on subagents, `agy`, and Gemini web. Gemini output is a draft: Claude still checks numbers, citations and answer keys. Gemini web's interface changes often, so automatic mode falls back to manual after two failed tries.

**ID** · Skill hanya teks panduan; tidak bisa mengganti model sesi yang berjalan. Pergantian nyata hanya dari `opusplan`, `/model` dan `/effort` yang kamu ketik, parameter `model`/`effort` pada subagent, `agy`, dan Gemini web. Hasil Gemini adalah draf: Claude tetap mengecek angka, sitasi, dan kunci jawaban. Tampilan Gemini web sering berubah, jadi mode otomatis kembali ke mode manual setelah dua kali gagal.

## Also worth installing / Layak dipasang juga

- [RTK](https://github.com/rtk-ai/rtk) (Apache-2.0 + BUSL-1.1 for Pro edition): compresses shell command output before it enters context. `winget install rtk-ai.rtk`, then `rtk init -g`, restart Claude Code, check with `rtk gain`. It patches `~/.claude/settings.json` (backup is made); review before installing. / RTK memangkas keluaran perintah shell sebelum masuk konteks. Ia mengubah `~/.claude/settings.json` (ada cadangan); periksa dulu sebelum memasang.
- [Ponytail](https://github.com/DietrichGebert/ponytail) (MIT, by DietrichGebert): makes agents write the smallest change that fully solves the task. Install it in both agents so Claude and Gemini follow the same rules. / Membuat agen menulis perubahan terkecil yang menyelesaikan tugas. Pasang di kedua agen supaya Claude dan Gemini memakai aturan yang sama.

```bash
# Claude Code
claude plugin marketplace add DietrichGebert/ponytail
claude plugin install ponytail@ponytail

# Antigravity CLI (agy): if it fails with "Access is denied", run it again
agy plugin install https://github.com/DietrichGebert/ponytail
```

Antigravity has no always-on hook for Ponytail; for always-on rules copy Ponytail's `AGENTS.md` into your project. / Di Antigravity, Ponytail tidak aktif terus-menerus; salin `AGENTS.md` milik Ponytail ke proyekmu.

## Author / Pembuat

Built by **Rahmat Riyadi**, Informatics student at Universitas Mulawarman, as part of a daily research and teaching workflow. / Dibuat oleh **Rahmat Riyadi**, mahasiswa Informatika Universitas Mulawarman, dari alur kerja riset dan mengajar sehari-hari.

[GitHub](https://github.com/riyadiambis) · [LinkedIn](https://linkedin.com/in/riyadi-ofisharu)

## License / Lisensi

MIT
