# Claude × Gemini Tandem

**Claude thinks. Gemini does the heavy lifting.**

Three skills that make Claude use fewer tokens by sending each job to the engine that fits it best. Claude stays the planner and the reviewer. Gemini does the long, repetitive, or bulky work and hands back a short report.

> 🇮🇩 Ringkasan Bahasa Indonesia ada di bagian bawah. / Indonesian summary at the bottom.

---

## The problem

Claude is great at judgment, but long work eats its limit fast:

- reading 10 PDF papers page by page
- browsing dozens of web pages for one research question
- rewriting 30 similar files
- looping a build until the tests pass

Most of those tokens go to **reading and repeating**, not to **thinking**.

## The idea

Let Claude decide and check. Let Gemini read, search, and type.

```mermaid
sequenceDiagram
    actor You
    participant Claude as Claude (planner + reviewer)
    participant Gemini as Gemini (worker)
    You->>Claude: Give a task
    Claude->>Gemini: Write a clear prompt
    Gemini->>Gemini: Do the long work
    Gemini-->>Claude: Short report only
    Claude-->>You: Checked result + next step
```

Claude never reads Gemini's whole process. It reads a short report, checks it, and moves on.

---

## Which skill runs? (decision flow)

```mermaid
flowchart TD
    A([You give Claude a task]) --> B{Small task?<br/>1 to 3 steps}
    B -- Yes --> C[Claude does it directly]
    B -- No --> D{Will it change<br/>files in a code repo?}
    D -- Yes --> E[gemini-eksekutor<br/>Gemini CLI writes the code]
    D -- No --> F{Research, long documents,<br/>images or previews?}
    F -- Yes --> G[gemini-web-hemat<br/>Gemini web or NotebookLM]
    F -- No --> H[atur-model<br/>pick Opus, Sonnet or Haiku]
    E --> I[Claude runs one cheap check<br/>report, tests, changed files]
    G --> J[Claude reads only the<br/>summary block]
    C --> K([Claude validates and decides])
    H --> K
    I --> K
    J --> K
```

**One rule keeps them from overlapping:**

| If the output is... | Use |
|---|---|
| a change to files in a repo | `gemini-eksekutor` |
| knowledge, ideas, a summary, an image, or a preview | `gemini-web-hemat` |
| a choice of which Claude model and effort to use | `atur-model` |

---

## The three skills

### 🧭 `atur-model`: pick the right Claude for the job
Light work goes to Haiku, normal work to Sonnet, hard judgment to Opus, each with a matching effort level. Long reading and searching move into subagents so only a summary returns to the main chat.

**Example:** "Find where this function is used across the project" runs on a cheap Haiku subagent instead of the main Opus session.

### 🛠️ `gemini-eksekutor`: delegate code work to Gemini CLI
Claude writes a precise brief, Gemini (through the Antigravity CLI `agy`) edits the files and runs the tests itself, then ends with a short verdict. Claude checks that verdict with one command instead of re-reading every diff.

**Example:** "Create 12 CRUD screens following this pattern" is written by Gemini; Claude only checks the verdict, the changed-file list, and the test result.

### 🌐 `gemini-web-hemat`: send research and media to Gemini web
Claude opens Gemini web or NotebookLM in your browser, sends the prompt, and pulls back **only** the summary between `<<<HASIL` and `HASIL>>>` (about 300 words), not the whole page.

Good for:
- **Deep research:** dozens of searches happen in Gemini, Claude gets the findings with source links
- **Paper Q&A:** ask NotebookLM about your own papers, answers come with citations
- **Long or scanned documents:** turned into short Markdown before Claude sees them
- **Images and Canvas previews:** things Claude cannot make itself
- **Drafts, brainstorming, question banks**

**Example:** "Find research gaps in burned-area mapping with Sentinel-2" becomes one Gemini Deep Research run; Claude receives a short summary, then validates it and finds the gaps.

Built-in fair-use limits: small volume (about 5 sends per session), you stay present, and it stops on any CAPTCHA or warning instead of working around it. Manual copy-paste is the fallback.

---

## Install

### Claude Code
```bash
git clone https://github.com/riyadiambis/claude-gemini-tandem.git
cp -r claude-gemini-tandem/skills/* ~/.claude/skills/
```
Restart Claude Code. To install for one project only, copy into `<project>/.claude/skills/` instead.

Optional (`~/.claude/settings.json`), Opus plans and Sonnet executes:
```json
{ "model": "opusplan", "effortLevel": "medium" }
```

### Claude app (web / desktop)
Upload the `skills/gemini-web-hemat` folder as a skill in your Claude settings. The other two skills are written for Claude Code.

## Requirements

| Skill | Needs |
|---|---|
| `atur-model` | Claude Code |
| `gemini-eksekutor` | Antigravity CLI (`agy`) installed and signed in (`agy models` to check). Windows path examples inside; adjust to your machine. |
| `gemini-web-hemat` | A Google account signed in to Gemini and NotebookLM, plus Claude in Chrome (or the Claude desktop built-in browser) for automatic mode |

## Honest limits

- A skill is guidance, not a switch. It cannot change the running session's model by itself; real switching comes from `/model`, `opusplan`, subagent settings, `agy`, or Gemini web.
- Gemini's output is a draft. Claude still checks numbers, citations, and answer keys.
- Gemini web's interface changes often. Automatic mode falls back to manual after two failed tries.
- Google's terms may limit automated use. The skill keeps volume low and never bypasses CAPTCHAs, but heavy daily use is safer through the manual fallback or the official Gemini API.

## Works well with

- [RTK](https://github.com/rtk-ai/rtk): compresses shell output before it reaches Claude (`winget install rtk-ai.rtk`, then `rtk init -g`). It edits `~/.claude/settings.json` (a backup is made); review first.
- [Ponytail](https://github.com/DietrichGebert/ponytail): makes agents write the smallest change that solves the task. Install in both Claude and `agy` so they follow the same rules.
  ```bash
  claude plugin marketplace add DietrichGebert/ponytail
  claude plugin install ponytail@ponytail
  agy plugin install https://github.com/DietrichGebert/ponytail
  ```

---

<details>
<summary><b>🇮🇩 Bahasa Indonesia</b></summary>

### Apa ini?
Tiga skill supaya Claude hemat token: **Claude berpikir dan memeriksa, Gemini mengerjakan yang berat.** Gemini membaca, mencari, dan mengetik; Claude hanya menerima laporan singkat lalu memvalidasinya.

### Skill mana yang jalan?
- **Tugas kecil (1 sampai 3 langkah):** Claude kerjakan langsung.
- **Mengubah berkas kode di repo:** `gemini-eksekutor` (Gemini CLI `agy` menulis kode, Claude cek dengan satu perintah).
- **Riset, dokumen panjang, gambar, preview:** `gemini-web-hemat` (Gemini web atau NotebookLM, Claude hanya membaca ringkasan).
- **Memilih model Claude:** `atur-model` (Haiku untuk ringan, Sonnet untuk biasa, Opus untuk penilaian sulit).

### Cara pasang
Claude Code: salin folder `skills/*` ke `~/.claude/skills/`, lalu mulai ulang. Aplikasi Claude: unggah folder `skills/gemini-web-hemat` sebagai skill.

### Batas
Skill hanya panduan, bukan saklar model. Hasil Gemini adalah draf yang tetap dicek Claude. Mode otomatis Gemini web dibatasi volume kecil, berhenti saat ada CAPTCHA atau peringatan, dan kembali ke salin-tempel manual kalau gagal.

</details>

---

## Author

Built by **Rahmat Riyadi**, Informatics student at Universitas Mulawarman, from a real daily workflow of research (remote sensing, machine learning) and teaching.

[GitHub](https://github.com/riyadiambis) · [LinkedIn](https://linkedin.com/in/riyadi-ofisharu)

## License

MIT
